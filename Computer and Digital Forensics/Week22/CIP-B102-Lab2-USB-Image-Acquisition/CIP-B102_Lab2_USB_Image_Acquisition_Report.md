# Forensic Acquisition Report: USB Image Acquisition

**Course:** ICDFA CIP-B102
**Lab:** Practical Lab 2: USB Image Acquisition
**Examiner:** Emmanuel Adie Ushie (Reg. No. C11/26/ICDF/17173)
**Date of acquisition:** 19 December 2026
**Method:** Linux `dd` on Kali Linux (VirtualBox)

---

## 1. Objective

To document a USB flash drive as evidence, acquire a forensic image of it using an approved method, verify the image's integrity with MD5 and SHA-256 hashes, confirm that the expected evidence file is present in the image, and record the process so that it can be repeated.

## 2. Evidence Documentation

| Field | Value |
|---|---|
| Case / Lab ID | CIP-B102 Lab 2 |
| Examiner | Emmanuel Adie Ushie |
| Evidence item | USB flash drive (personal test device) |
| Brand / description | VendorCo ProductCode (as reported by `lsblk`) |
| Capacity | 14.6 GiB (15,728,640,000 bytes) |
| Source device on acquisition system | `/dev/sdb` (partition `/dev/sdb1`, FAT/vfat) |
| Date and time prepared | Sat Dec 19 2026, 09:28:02 (VM clock, shown as EST) |
| Acquisition method | Raw (dd) image of the whole device |
| Tool and version | `dd` (GNU coreutils) 9.10 |
| Acquisition system | Kali Linux 2026.2 in Oracle VirtualBox, USB passed through to the VM |
| Image filename | `CIPB102_Lab4_Emmanuel_Ushie_USB.dd` |
| Image storage location | `~/CIP-B102-Lab4/` on the Kali VM (internal disk, not the source USB) |
| Hash algorithms | MD5 and SHA-256 |

## 3. Procedure and Results

### 3.1 Source USB identification

The USB was attached to the Kali VM and identified with `lsblk` by its size (14.6G), model and vfat file system. The VM's system disk (`sda`, 80.1G, ext4) was clearly distinguished from the evidence device (`sdb`) before any low-level command was run.

```bash
lsblk -o NAME,SIZE,MODEL,VENDOR,FSTYPE,MOUNTPOINT
```

<img width="297" height="115" alt="01_usb_identification" src="https://github.com/user-attachments/assets/0597e7b8-f901-4f5c-8138-f0da6f557097" />


*Figure 1: The USB is visible on the acquisition system as `sdb` (14.6G, partition `sdb1`, vfat).*

### 3.2 Evidence preparation

A folder named `CIP-B102-Lab4-Evidence` (the name given in the lab brief) was created on the USB. It contains `emmanuel_ushie.txt`, which records the examiner's name, registration number, the date, and a statement that the USB was prepared for a controlled forensic acquisition lab. The USB was then unmounted and set read-only at the device level before imaging.

```bash
sudo blockdev --setrw /dev/sdb
sudo mount /dev/sdb1 /mnt/usb
sudo mkdir /mnt/usb/CIP-B102-Lab4-Evidence
printf "Name: Emmanuel Adie Ushie\nReg No: C11/26/ICDF/17173\nDate: $(date)\nThis USB was prepared for a controlled forensic acquisition lab.\n" | sudo tee /mnt/usb/CIP-B102-Lab4-Evidence/emmanuel_ushie.txt
ls -l /mnt/usb/CIP-B102-Lab4-Evidence
sudo umount /mnt/usb
sudo blockdev --setro /dev/sdb
```

<img width="1700" height="335" alt="02_evidence_creation" src="https://github.com/user-attachments/assets/a4bc6056-3147-402f-b725-16b627ed5905" />


*Figure 2: Evidence folder and file created. The file is 155 bytes and its contents are shown.*

### 3.3 Acquisition and hashing

The source device was hashed first, the image was then acquired with `dd`, and the image was hashed afterwards. The image was written to the Kali VM's internal disk, not to the source USB.

```bash
sudo md5sum /dev/sdb
sudo sha256sum /dev/sdb
IMG=CIPB102_Lab4_Emmanuel_Ushie_USB.dd
dd --version | head -1
date; sudo dd if=/dev/sdb of=$IMG bs=4M status=progress conv=noerror,sync; date
md5sum $IMG
sha256sum $IMG
sudo blockdev --getsize64 /dev/sdb; stat -c %s $IMG
```

<img width="1700" height="415" alt="03_acquisition_and_hashes" src="https://github.com/user-attachments/assets/fc368ff4-0462-4dc7-9b40-11392e332ea0" />


*Figure 3: `dd` acquisition output with the source and image hashes and sizes.*

| Item | Value |
|---|---|
| Acquisition start | Sat Dec 19 2026, 10:49:29 (VM clock) |
| Acquisition end | Sat Dec 19 2026, 11:30:43 (VM clock) |
| Duration / rate | 2,466.54 s at 6.4 MB/s |
| Records in / out | 3750+0 / 3750+0 |
| Bytes copied | 15,728,640,000 |
| Read errors reported | None |

`dd` was run with `conv=noerror,sync` so that a read error would not stop the acquisition and unreadable blocks would be zero-padded to keep offsets aligned. No errors occurred. The device size is exactly 3,750 blocks of 4 MiB, so no padding was added and the image size equals the device size.

### 3.4 Hash verification

| Value | Source `/dev/sdb` | Image `.dd` | Match |
|---|---|---|---|
| MD5 | `2cb327b8946ae665ad4414dfeedfa129` | `2cb327b8946ae665ad4414dfeedfa129` | Yes |
| SHA-256 | `c3be9a326995e9178703fa744b396d8a296b68bf017b986e059152f7ccab851f` | `c3be9a326995e9178703fa744b396d8a296b68bf017b986e059152f7ccab851f` | Yes |
| Size (bytes) | 15,728,640,000 | 15,728,640,000 | Yes |

Both hash algorithms and the byte sizes match, so the image is a bit-for-bit copy of the source device as read at acquisition time.

### 3.5 Image validation

The acquired image was attached read-only as a loop device and its partition was mounted read-only, to confirm that the expected evidence file is present inside the image.

```bash
cd ~/CIP-B102-Lab4
IMG=CIPB102_Lab4_Emmanuel_Ushie_USB.dd
LOOP=$(sudo losetup -rPf --show $IMG); echo $LOOP
sudo mkdir -p /mnt/evidence
sudo mount -o ro ${LOOP}p1 /mnt/evidence
ls -l /mnt/evidence/CIP-B102-Lab4-Evidence
cat /mnt/evidence/CIP-B102-Lab4-Evidence/emmanuel_ushie.txt
sudo umount /mnt/evidence && sudo losetup -d $LOOP
```

<img width="500" height="168" alt="04_validation" src="https://github.com/user-attachments/assets/ffeec07b-8333-4333-ac6d-bf9c12a8afcb" />

*Figure 4: `emmanuel_ushie.txt` read from inside the acquired image.*

**Result:** The image attached as `/dev/loop0` and its partition mounted read-only. The folder `CIP-B102-Lab4-Evidence` contains `emmanuel_ushie.txt` (155 bytes), and its contents read from inside the image are identical to the file created in Section 3.2 (Figure 2). The evidence file is present in the acquired image.

## 4. Findings

- The USB was correctly identified as `/dev/sdb` and distinguished from the VM system disk.
- The evidence folder and file were created, with the file contents recorded.
- A raw image of the whole device was acquired with `dd` with no read errors.
- MD5 and SHA-256 hashes of the source and the image are identical, confirming integrity.
- The image was validated read-only and contains the expected evidence file (Section 3.5).

## 5. Risks and Limitations of Low-Level Imaging Tools

- **Wrong device selection.** `dd` writes exactly where it is told to. Swapping `if=` and `of=`, or choosing the system disk, destroys data without warning. The device was confirmed with `lsblk` by size, model and file system before every command.
- **No built-in safeguards.** `dd` does not ask for confirmation, so each command was checked before running. Device names also differ between machines and sessions, so example names were never copied blindly.
- **Software write-blocking only.** The USB was set read-only with `blockdev --setro`, which protects against accidental writes by the operating system. It is not a hardware write blocker and does not replace one in real casework.
- **Virtualised USB passthrough.** The device was read through VirtualBox passthrough, which was slow (6.4 MB/s) and adds a layer between the device and the examiner.
- **Pre-existing content.** Before the evidence folder was created, the USB already held other items from earlier use, including a folder named `CIP-B102-Lab-Evidence` and the Windows `System Volume Information` folder. They were not altered and are part of the acquired image.
- **Preparation before write-blocking.** The USB was mounted read-write only to create the lab evidence file, and was set read-only before any hashing or imaging. This is acceptable for a training exercise, but real evidence would never be modified before acquisition.

## 6. Reflection

This lab showed how easy it is to make a serious mistake with low-level tools. Early on, I typed the placeholder device name `sdX1` from the lab example instead of the real device, and the mount failed harmlessly. That was a useful lesson in checking `lsblk` before running anything. A second problem came from the write-protect setting: after running `blockdev --setro`, creating files on the USB failed with "Read-only file system", which showed that the write-protection works. I had to re-enable writing briefly to prepare the evidence file, then protect the device again before acquisition. Finally, hashing a 14.6 GB device three times over a virtualised USB connection took a long time, so I learned to plan for the duration and avoid interrupting running commands.

## 7. Conclusion

A forensic image of the USB flash drive was acquired using `dd` on Kali Linux. The MD5 and SHA-256 hashes of the source device and the image match exactly, and the sizes are identical (15,728,640,000 bytes), so the image is a faithful copy. The expected evidence file was confirmed to be present in the image. The acquisition process, commands, outputs and results are documented here and can be repeated.

---

## Appendix A: Supporting Files

| File | Description |
|---|---|
| `screenshots/` | Figures 1 to 4 used in this report |
| `evidence/lab_log.txt` | Full terminal session log recorded with `script` |
| `README.md` | Repository overview and verification steps |

The 14.6 GB image file is not included in this repository because of its size. Its hashes are listed in Section 3.4 for verification.
