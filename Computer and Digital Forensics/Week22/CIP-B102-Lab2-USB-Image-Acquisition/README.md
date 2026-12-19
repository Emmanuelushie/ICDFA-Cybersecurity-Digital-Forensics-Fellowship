# CIP-B102 Lab 2: USB Image Acquisition

Forensic acquisition and integrity verification of a USB flash drive using `dd` on Kali Linux.

**Course:** ICDFA CIP-B102
**Examiner:** Emmanuel Adie Ushie (Reg. No. C11/26/ICDF/17173)
**Date:** 19 December 2026

## Summary

A USB flash drive was prepared with a controlled evidence file, imaged as a raw `dd` image, and verified by comparing MD5 and SHA-256 hashes of the source device and the image. All values match.

| Item | Result |
|---|---|
| Source device | `/dev/sdb`, 14.6 GiB (15,728,640,000 bytes) |
| Tool | `dd` (GNU coreutils) 9.10 |
| Image | `CIPB102_Lab4_Emmanuel_Ushie_USB.dd` |
| MD5 (source = image) | `2cb327b8946ae665ad4414dfeedfa129` |
| SHA-256 (source = image) | `c3be9a326995e9178703fa744b396d8a296b68bf017b986e059152f7ccab851f` |
| Read errors | None |
| Evidence file found in image | Yes (see report, Section 3.5) |

## Repository contents

| Path | Description |
|---|---|
| [`CIP-B102_Lab2_USB_Image_Acquisition_Report.md`](CIP-B102_Lab2_USB_Image_Acquisition_Report.md) | Full forensic report |
| `screenshots/` | Screenshots referenced in the report |
| `evidence/lab_log.txt` | Terminal session log recorded with `script` |

The 14.6 GB image is not stored here because of its size. The hashes above can be used to verify it.

## Method in brief

1. Identify the USB with `lsblk` and confirm it is the correct device.
2. Create `CIP-B102-Lab4-Evidence/emmanuel_ushie.txt` on the USB, then set the device read-only with `blockdev --setro`.
3. Hash the source device (MD5 and SHA-256).
4. Acquire the image:
   ```bash
   sudo dd if=/dev/sdb of=CIPB102_Lab4_Emmanuel_Ushie_USB.dd bs=4M status=progress conv=noerror,sync
   ```
5. Hash the image and compare with the source hashes and sizes.
6. Mount the image read-only through a loop device and confirm the evidence file is present.

## Verifying the image

If you have the image file, check it against the recorded hashes:

```bash
md5sum CIPB102_Lab4_Emmanuel_Ushie_USB.dd
sha256sum CIPB102_Lab4_Emmanuel_Ushie_USB.dd
```

## Environment

- Kali Linux 2026.2 in Oracle VirtualBox on a Windows host
- USB device passed through to the VM
- Image stored on the VM's internal disk, not on the source USB

## Notes

- Write-blocking was done in software (`blockdev --setro`). A hardware write blocker would be required in real casework.
- All work was done on a personal test USB drive, in a training environment.
