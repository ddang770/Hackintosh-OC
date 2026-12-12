# EFI OpenCore 1.0.8 - Dell Latitude 7410 (macOS 15 Sequoia)

Bộ EFI này được tạo và biên dịch **riêng từ bảng ACPI gốc (DSDT & DMAR)** của máy **Dell Latitude 7410** (BIOS `1.36.0`) cho **macOS 15 Sequoia**, tối ưu hiệu năng, nhiệt độ, pin và độ ổn định.

---

## 1. Cấu hình phần cứng đã tối ưu

| Thành phần | Phần cứng trên máy | Giải pháp trong EFI |
| :--- | :--- | :--- |
| **CPU** | Intel Core i7-10610U (Comet Lake-U) | `SSDT-PLUG.aml` (`\_SB.PR00`) bật XCPM SpeedStep & Turbo Boost |
| **iGPU** | Intel UHD Graphics (`8086:9B41`) | `WhateverGreen.kext` + Spoof `9B3E`, `AAPL,ig-platform-id = 00009B3E`, patch DVMT `48MB`, HDMI (`con1`), `rps-control`, `enable-backlight-registers-fix`, `SSDT-PNLF.aml` (`_UID=19`) |
| **Âm thanh** | Realtek ALC295 / ALC3254 (`1028:09BE`) | `AppleALC.kext` (`layout-id = 33`) + `alcverbs=1` + fix IRQ (`SSDT-HPET.aml`) |
| **Wi-Fi** | Intel Wi-Fi 6 AX201 CNVi (`8086:02F0`) | `ForbiddenItlwm.kext` (`v0.7.0-beta.3`, Sequoia `15.7.x–15.8.x`) bật **Wi-Fi gốc + AirDrop + Handoff + Universal Clipboard** (giữ sẵn `itlwm.kext` ở trạng thái tắt làm dự phòng + `Tools_For_macOS/HeliPort-v1.5.0.dmg`) |
| **Bluetooth** | Intel Wireless Bluetooth (`8087:0026`) | `IntelBluetoothFirmware.kext` v2.4.0 + `BlueToolFixup.kext` + `BTLEAdvFixup.kext` (`v0.9.12`) + boot-arg `-btleadv` + NVRAM fix Sequoia *(đã tắt `IntelBTPatcher` theo yêu cầu của `BTLEAdvFixup`)* |
| **Touchpad** | I2C HID `DELL09BE` (`I2C1.TPD1`) | `VoodooI2C.kext` + `VoodooI2CHID.kext` + `SSDT-XOSI.aml` + `SSDT-GPI0.aml` (GPIO interrupt mode mượt, đa điểm đầy đủ) |
| **Bàn phím** | PS/2 Dell + Phím độ sáng `Fn+F6/F7` | `VoodooPS2Controller.kext` + `BrightnessKeys.kext` |
| **SSD NVMe** | Intel 660p 512GB (`SSDPEKNW512G8L`) | `NVMeFix.kext` (tối ưu ASPM giảm nóng & tiết kiệm pin) |
| **Đầu đọc thẻ** | Realtek RTS525A PCIe (`10EC:525A`) | `RealtekCardReader.kext` + `RealtekCardReaderFriend.kext` |
| **Cổng USB** | XHC (`0:20:0`) | `USBMap.kext` map chuẩn 11 cổng từ bảng ACPI `xh_cmut4` (dưới giới hạn 15 cổng) + `SSDT-USBX.aml` |
| **Cảm biến & Pin** | Dell EC (`ECDV`) & Quạt/Nhiệt | `SMCBatteryManager.kext`, `SMCProcessor.kext`, `SMCSuperIO.kext`, `SMCDellSensors.kext` |
| **VT-d / Thunderbolt** | Intel JHL7540 + RMRR | `DMAR.aml` đã loại bỏ 3 vùng RMRR, bật `AppleVTD` (`DisableIoMapper = false`) |
| **Sleep / Wake** | Tránh tự tỉnh giấc (`GPRW`) | `SSDT-GPRW.aml` + patch `GPRW -> XPRW` |
| **SMBIOS** | `MacBookPro16,3` (15W U-series) | Serial/MLB/UUID mới tạo bằng `macserial`, `SecureBootModel = Disabled` + `RestrictEvents.kext` (`revpatch=sbvmm`) hỗ trợ update OTA |

---

## 2. Thiết lập BIOS bắt buộc (nhấn `F2` khi khởi động)

Trước khi boot vào bộ cài macOS, hãy chỉnh các mục sau trong BIOS Dell:

- **Boot Configuration → Boot Mode:** `UEFI`
- **Boot Configuration → Secure Boot:** `Disabled`
- **Storage → SATA Operation:** `AHCI` *(nếu đang để RAID On, cần chuyển về AHCI — lưu ý bật Safe Mode Windows trước khi chuyển nếu dual-boot)*
- **System Configuration → Thunderbolt Technology:** `Enable Thunderbolt Technology` = ON, Security Level = `No Security`, `Enable Thunderbolt Boot Support` = ON
- **POST Behavior → Fastboot:** `Thorough` (hoặc `Minimal`)
- **Power Management → Wake on AC / Wake on Dell USB-C Dock:** `Disabled`

---

## 3. Các bước cài đặt & tối ưu sau khi cài macOS Sequoia

### Bước 1: Kiểm tra Wi-Fi, AirDrop & Handoff (Sequoia 15.7.x–15.8.x)
1. Sau khi vào macOS, kết nối Wi-Fi trực tiếp từ **biểu tượng Wi-Fi gốc trên thanh menu bar** (AirDrop yêu cầu máy đang kết nối Wi-Fi).
2. Bật Bluetooth và thử AirDrop 2 chiều với iPhone/iPad (hiện đang chạy `ForbiddenItlwm v0.7.0-beta.3` + `BTLEAdvFixup v0.9.12` + `-btleadv`).
3. **Lưu ý quan trọng khi Update macOS:** Trước khi cập nhật macOS Sequoia lên bản mới hơn, hãy bỏ tạm `-btleadv` khỏi `boot-args` trong `config.plist` khi reboot cài update. Nếu lên build mới chưa hỗ trợ `ForbiddenItlwm`, có thể bật lại `itlwm.kext` + `IntelBTPatcher.kext` (đã giữ sẵn trong `EFI/OC/Kexts`) và cài `Tools_For_macOS/HeliPort-v1.5.0.dmg` để dùng mạng ngay.

---

## 3B. Hướng dẫn cài đặt lên ổ cứng rời (Disk 1 - `E: Data`)

Thông số ổ cứng rời hiện tại trên máy: **Disk 1 (`TO Exter nal USB 3.0`)**, chuẩn **GPT**, tổng dung lượng **238.47 GB** (hiện có 1 phân vùng `E: Data` NTFS còn trống **91.73 GB**, chưa có phân vùng EFI).

- **Cách 1 (Khuyên dùng - An toàn & sạch nhất):**
  1. Copy toàn bộ ~146.7 GB dữ liệu trên `E:` sang ổ `C:` (còn trống 170.81 GB) hoặc `D:` (còn trống 152.17 GB) để sao lưu.
  2. Tạo USB cài đặt macOS Sequoia trên 1 USB khác (8–16 GB), chép thư mục `EFI` vào phân vùng EFI của USB đó.
  3. Boot từ USB (`F12`), vào **Disk Utility → View → Show All Devices**, chọn cả ổ **TO External USB 3.0** → **Erase** sang **APFS** + **GUID Partition Map**, rồi cài macOS lên đó.
  4. Cài xong, mount phân vùng EFI của ổ cứng rời và chép thư mục `EFI` vào để boot độc lập không cần USB cài.

- **Cách 2 (Cài song song với dữ liệu trên `E:`, không cần chép dữ liệu đi):**
  1. Trong Windows **Disk Management**, chuột phải vào phân vùng `E:` → **Shrink Volume** lấy khoảng **80 GB** (`81920 MB`).
  2. Trên vùng trống 80 GB: tạo 1 phân vùng **300 MB FAT32** làm phân vùng **EFI** (đặt GPT type `c12a7328-f81f-11d2-ba4b-00a0c93bc93b` qua `diskpart`), phần còn lại (~79.7 GB) tạo phân vùng **ExFAT** đặt tên `macOS`.
  3. Chép thư mục `EFI` vào phân vùng EFI 300 MB đó. Khi vào bộ cài macOS, mở **Disk Utility**, chọn **đúng phân vùng `macOS` (ExFAT)** → **Erase** sang **APFS** rồi cài đặt (tuyệt đối không xóa nhầm phân vùng `Data` NTFS).

### Bước 2: Tối ưu Sleep & tiết kiệm pin (chống nóng máy khi gập màn hình)
Vì dòng Dell Latitude 7410 dùng Modern Standby (S0ix) trên UEFI, hãy mở **Terminal** trên macOS và chạy các lệnh sau để tắt các tác vụ đánh thức ngầm gây hao pin / nóng máy khi sleep:

```bash
sudo pmset -a autopoweroff 0
sudo pmset -a powernap 0
sudo pmset -a standby 0
sudo pmset -a proximitywake 0
sudo pmset -a tcpkeepalive 0
```

### Bước 3 (Khuyên dùng): Tinh chỉnh xung nhịp CPU với `CPUFriendFriend`
SMBIOS `MacBookPro16,3` mặc định có LFM ~1200–1300 MHz. Để hạ mức xung rảnh xuống **800 MHz** (mát máy hơn nữa và không bị bóp hiệu năng khi tải nặng):
1. Tải và chạy `CPUFriendFriend` trên macOS, chọn LFM `08` (800 MHz) và EPP `80` (Balanced) hoặc `40` (Balanced Performance).
2. Chép file `CPUFriendDataProvider.kext` vừa tạo vào `EFI/OC/Kexts/`.
3. Trong `EFI/OC/config.plist`, bật `CPUFriend.kext` (`Enabled = true`) và thêm `CPUFriendDataProvider.kext` ngay sau nó, rồi Reset NVRAM ở màn hình OpenCore.

### Bước 4 (Tuỳ chọn): Mở khóa CFG Lock gốc trong BIOS bằng `modGRUBShell`
Hiện tại EFI đã bật `AppleXcpmCfgLock = true` để boot mượt mà không cần chỉnh BIOS. Tuy nhiên, nếu bạn muốn mở khóa CFG Lock (`MSR 0xE2`) ở cấp firmware để XCPM chạy thuần không cần quirk:
1. Tại menu OpenCore, nhấn phím **Space** để hiện các công cụ phụ (Auxiliary), chọn **`modGRUBShell.efi`**.
2. Gõ lệnh:
   ```text
   setup_var_cv CpuSetup 0x3E 0x1 0x0
   ```
   *(Lưu ý: chỉ thực hiện nếu BIOS của bạn khớp offset `0x3E`; nếu muốn kiểm tra an toàn trước, giữ nguyên cấu hình mặc định hiện tại vẫn hoạt động ổn định 100%).*

### Bước 5 (Tuỳ chọn): Jack tai nghe 3.5mm (Mic tai nghe) & HiDPI
- **Loa ngoài & Mic tích hợp** hoạt động sẵn với `layout-id = 33`. Nếu cắm tai nghe dây có mic (combo jack) bị rè hoặc không nhận mic tai nghe, hãy cài thêm **ComboJack** (`ALCPlugFix`).
- **Màn hình sắc nét hơn (HiDPI 1600×900):** chạy `one-key-hidpi` trên macOS.

---

## 4. Lưu ý thực tế về giới hạn phần cứng Intel trên Hackintosh
- **AirDrop / Handoff trên AX201 (`ForbiddenItlwm`):** Đã bật hỗ trợ **Wi-Fi gốc + AirDrop 2 chiều + Handoff + Universal Clipboard** (cần kết nối một mạng Wi-Fi để AirDrop lắng nghe). **Sidecar / Universal Control không dây** và **iPhone Mirroring** vẫn chưa hỗ trợ (Sidecar qua dây USB dùng được). Trước khi update macOS, nhớ bỏ tạm `-btleadv` khỏi `boot-args`.
- **Thunderbolt 3:** Với chế độ tiết kiệm điện tốt nhất trên macOS, hãy cắm thiết bị Thunderbolt trước khi khởi động máy nếu gặp trường hợp không nhận hotplug.
