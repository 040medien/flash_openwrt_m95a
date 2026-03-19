# flash_openwrt_m95a

Cache and flash OpenWrt on a class of cheap AliExpress repeaters that expose the vendor UI on `192.168.11.1` but identify at runtime as `TL-WR941ND v6`.

This project ships a standalone Python script, [flash_openwrt_m95a.py](flash_openwrt_m95a.py), that:

- downloads and caches the official OpenWrt firmware image while internet is available
- verifies the cached image against the published SHA256 checksum
- uses the vendor HTTP API on `192.168.11.1` to launch a temporary shell
- serves the cached image from the host to the router over the local subnet
- runs `sysupgrade` on the device without requiring internet after you move onto the router subnet

## What This Is For

This was built for a cheap M-95A repeater/router that:

- Is available at `https://www.aliexpress.com/i/1005010789126423.html`
- Is at its core a TP-Link TL-WR941N/ND v6 clone (2 100M RJ45 ports, 300Mbps 802.11 b/g/n wifi, 4 antennas)
- starts on `192.168.11.1`
- serves a lighttpd-based vendor wizard UI with the options "WISP (or Repeater) Mode" and "AP Mode Settings", but *NOT* "Router Mode Settings"
- exposes vendor API requests at `/protocol.csp`
- is vulnerable to command injection via `wisp_conf`
- ultimately boots correctly with the OpenWrt `tl-wr941nd-v6` image

The exact vendor firmware observed during development reported:

- `fmversion: TP9343-4MB-v21-lcj-en-p2`
- `hardversion: AR9341-V1.0`
- stock LAN IP `192.168.11.1`

The running board profile on the device identified itself as:

- `tl-wr941nd-v6`
- `TP-Link TL-WR941N/ND v6`
- `LEDE 17.01-SNAPSHOT`
- `4 MiB` flash

## Firmware Used

The script is pinned to the official archived OpenWrt image:

- URL:
  `https://downloads.openwrt.org/releases/18.06.9/targets/ar71xx/tiny/openwrt-18.06.9-ar71xx-tiny-tl-wr941nd-v6-squashfs-sysupgrade.bin`
- SHA256:
  `5882cbd8731d5b0a6cdf6f8dca453212d894ba9d4c8398a66193882b6e0e6b30`

Why this image:

- the device only has `4 MiB` of flash memory
- the device accepted the archived `tl-wr941nd-v6` image in dry-run validation
- the device ultimately booted successfully to OpenWrt on `192.168.1.1`

## Requirements

- Python 3
- a host connected directly to the device's Ethernet port
- the host on the same subnet as the vendor firmware, usually `192.168.11.0/24`
- internet access at least once to populate the firmware cache

No external Python packages are required.

## Why Caching Matters

The practical problem with these devices is that once your host moves onto the vendor subnet, your internet path may disappear. The script solves that by separating firmware acquisition from flashing:

1. Download and verify the firmware while internet is still available.
2. Cache it locally.
3. Later, when connected to the router on `192.168.11.0/24`, serve that cached file directly from your host to the router.

## Usage

### 1. Preload the cache

Run this while you still have internet:

```sh
python3 flash_openwrt_m95a.py --download-only -v
```

This downloads:

- the OpenWrt image
- the `sha256sums` file when reachable

If the checksum file cannot be fetched, the script falls back to the embedded known-good SHA256.

### 2. Test the full flow without flashing

Once your host is on the router subnet:

```sh
python3 flash_openwrt_m95a.py --test -v
```

This will:

- verify the cached firmware
- exploit the vendor `wisp_conf` endpoint to launch a temporary telnet shell on port `2323`
- copy the cached image to `/tmp` on the router
- run `sysupgrade -T`

### 3. Perform the actual flash

```sh
python3 flash_openwrt_m95a.py --flash -v
```

This follows the same path, then runs:

```sh
sysupgrade -n /tmp/<image>
```

## Important Behavior

The script requires an explicit mode. It will refuse to run unless you choose exactly one of:

- `--download-only`
- `--test`
- `--flash`

This is intentional to prevent accidental flashing.

## Default Network Assumptions

Vendor firmware phase:

- router IP: `192.168.11.1`
- host should be on `192.168.11.0/24`

Post-flash OpenWrt phase:

- router IP: `192.168.1.1`
- you may need to set your host manually to `192.168.1.2/24`

After a successful flash, the script prints the reminder:

```text
If the flash completed, set your host NIC to 192.168.1.2/24 and browse to http://192.168.1.1/
```

## SSH on the Archived Image

The archived image uses older SSH host key algorithms. On modern macOS/OpenSSH clients, connect like this:

```sh
ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa root@192.168.1.1
```

## Command Flow

At a high level, the script does this:

1. Ensure the firmware file is cached locally and matches SHA256.
2. Detect the host IP to advertise back to the router.
3. Use the vendor `/protocol.csp` endpoint on `192.168.11.1`.
4. Inject:

```text
$(telnetd -l /bin/sh -p 2323)
```

into the vulnerable `wisp_conf` request.
5. Wait for the temporary shell to appear on `2323/tcp`.
6. Start a local HTTP server on the host.
7. Have the router `wget` the cached image into `/tmp`.
8. Run either:

```sh
sysupgrade -T /tmp/<image>
```

or:

```sh
sysupgrade -n /tmp/<image>
```

## Example Full Session

```sh
python3 flash_openwrt_m95a.py --download-only -v
python3 flash_openwrt_m95a.py --test -v
python3 flash_openwrt_m95a.py --flash -v
```

Then reconfigure your NIC:

```text
IP: 192.168.1.2
Mask: 255.255.255.0
Gateway: leave empty
```

And open:

```text
http://192.168.1.1/
```

## Troubleshooting

### The script says the router is unreachable on `192.168.11.1:80`

Make sure:

- you are directly connected to the device
- your host is on `192.168.11.0/24`
- the vendor firmware is actually booted

### The exploit shell on `2323` never appears

The script depends on the vendor `wisp_conf` injection path. If your firmware differs materially from the one described above, it may not be vulnerable or may use different parameter handling.

### The device never appears on `192.168.1.1` after flash

Try:

- setting a static host IP like `192.168.1.2/24`
- checking link state on the Ethernet interface
- forcing recovery/Breed mode if the device no longer responds on either subnet

### The cached file is present but the script still refuses to use it

The script verifies SHA256 on every run. If the file is corrupted or incomplete, it will stop rather than flash a bad image.

## Limitations

- This is not a generic OpenWrt flasher for arbitrary routers, including the peater/funpeater routers that have a similar exploit but different CPUs.
- It is tailored to a vendor firmware family reachable at `192.168.11.1`.
- It assumes the `TL-WR941ND v6` archived OpenWrt image is the correct target.
- It assumes a directly connected local network path from host to router.

## Safety

Flashing firmware always carries risk. In particular:

- do not use this script on devices you have not identified
- do not substitute a larger or different-target image without understanding the flash layout
- keep a recovery path available if the device exposes Breed or serial/UART access

## References

- OpenWrt archived image:
  `https://downloads.openwrt.org/releases/18.06.9/targets/ar71xx/tiny/`
- Exploit/write-up that informed the shell-launch path:
  `https://geekness.eu/hacking-cheap-wifi-repeaters-part-2`
