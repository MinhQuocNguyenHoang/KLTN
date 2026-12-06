# Hướng dẫn Nạp & Boot Linux trên Board STM32MP157D-DK1 (Central Gateway)

**Dự án:** KLTN — Automotive Central Gateway & Secure FOTA over CAN-FD  
**Phần cứng áp dụng:** `STM32MP157D-DK1` (`Board MB1272 Var3.0 Rev.C-03`, `CPU STM32MP157DAC Rev.Z`)  
**Tài liệu tham chiếu:** STMicroelectronics *UM2534* (Discovery kits with STM32MP157 MPUs), *DS12504* (STM32MP157A/D), [STM32MPU Wiki — Starter Package](https://wiki.st.com/stm32mpu/wiki/STM32MP15_Discovery_kits_-_Starter_Package), [SPEC.md](../architecture/SPEC.md), [PLAN.md](../architecture/PLAN.md)

---

## 1. Bản đồ Cổng kết nối, Công tắc & Nút nhấn

Trước khi thao tác trên mạch, cần phân biệt đúng 4 cổng và 2 nút/công tắc quan trọng trên `STM32MP157D-DK1`:

| Ký hiệu | Loại / Vị trí | Chức năng | Lưu ý an toàn |
|---|---|---|---|
| **`CN6`** (`PWR_IN`) | USB Type-C | **Nguồn chính 5V / 3A** nuôi toàn bộ MPU (`STM32MP157`, PMIC `STPMIC1`, `DDR3L`, Ethernet) | **Bắt buộc cắm khi chạy board.** Dùng củ sạc/nguồn 5V–3A ổn định; tránh cấp từ cổng USB laptop yếu (< 1.5A) dễ gây sụt áp và tự reset giữa chừng. |
| **`CN11`** (`ST-LINK`) | USB Micro-B | Kết nối mạch nạp **ST-LINK/V2-1** và cổng **Serial Console (VCP)** nối với `UART4` (`/dev/ttyACM0`) | **Chỉ cấp nguồn cho riêng mạch ST-LINK (`5V_STLINK`), KHÔNG nuôi chip `STM32MP157`.** Nếu chỉ cắm `CN11` mà không cắm `CN6`, PC vẫn thấy `/dev/ttyACM0` nhưng màn hình log sẽ trắng trơn. |
| **`CN7`** (`USB_OTG`) | USB Type-C | USB OTG / nạp Recovery DFU qua `STM32CubeProgrammer` | Khi boot từ thẻ microSD, **không cắm nguồn vào cổng này**. |
| **`CN15`** | Khe microSD | Chứa toàn bộ hệ điều hành (`sdcard.img` / `.raw`) | **Chỉ cắm/tháo thẻ khi board đã tắt điện hoàn toàn.** |
| **`SW1`** | DIP Switch (mặt dưới board) | Chọn nguồn boot (`BOOT0`, `BOOT2`; chân `BOOT1` nối cứng mức `0`) | Xem bảng cấu hình `SW1` bên dưới. |
| **`B2`** | Nút nhấn màu **đen** (`RESET`) | Reset cứng toàn hệ thống (`NRST`) | Dùng để khởi động lại từ đầu khi đã mở sẵn terminal serial nhằm bắt trọn log TF-A. |
| **`B1`** | Nút nhấn (`WAKE-UP`) | Đánh thức PMIC (`PONKEY` / `PA0`) từ chế độ nguồn thấp | Không dùng để reset cứng. |

### Cấu hình công tắc Boot `SW1` (mặt dưới board)

| Chế độ Boot | `BOOT2` | `BOOT0` | Mục đích sử dụng |
|---|---|---|---|
| **Boot từ thẻ microSD (`CN15`)** | **`ON` (`1`)** | **`ON` (`1`)** | Chế độ dùng thường xuyên để chạy OpenSTLinux / Buildroot. |
| **USB DFU Recovery (`CN7`)** | **`OFF` (`0`)** | **`OFF` (`0`)** | Dùng khi nạp qua cáp USB-C bằng `STM32CubeProgrammer` (khi không dùng đầu đọc thẻ SD). |

---

## 2. Quy tắc Cắm nguồn — Tắt máy — Rút dây an toàn

Tuân thủ đúng thứ tự theo khuyến cáo của **UM2534** để tránh lỗi nhận USB, tránh rò điện ngược (back-powering) qua chân UART/SWD và tránh hỏng hệ thống tệp `ext4` trên thẻ microSD:

### Thứ tự CẮM & BẬT nguồn
1. Kiểm tra `SW1`: gạt cả **`BOOT0 = ON`** và **`BOOT2 = ON`**.
2. Cắm thẻ microSD đã nạp vào khe **`CN15`**.
3. Cắm nguồn 5V/3A vào **`CN6`** (`PWR_IN`) **trước**.
4. Cắm dây Micro-USB từ **`CN11`** (`ST-LINK`) vào máy tính.
5. Mở terminal serial trên PC (`115200 8N1`, `/dev/ttyACM0`).
6. Bấm nút **`B2` (nút đen `RESET`)** để khởi động lại và quan sát trọn vẹn log từ dòng đầu tiên.

### Thứ tự TẮT máy & RÚT dây
1. **Tắt Linux mềm trước:** Gõ lệnh `poweroff` trên serial console, chờ đến khi log báo `reboot: Power down` hoặc `System halted` (đảm bảo kernel đã `sync` và unmount sạch thẻ SD).
2. **Đóng terminal serial** (`Ctrl+A` rồi `X` với `minicom`; `Ctrl+A` rồi `Ctrl+X` với `picocom`).
3. **Rút dây `CN11` (Micro-B nối PC) trước.**
4. **Rút dây nguồn chính `CN6` (USB-C 5V/3A) sau cùng.**
5. Chỉ tháo thẻ microSD (`CN15`) sau khi cả hai dây đã rút hẳn.

> **Câu nhớ nhanh:**
> - **Cắm:** `SD` → `CN6 (nguồn)` → `CN11 (PC)` → mở terminal → bấm `B2`.
> - **Rút:** `poweroff` → đóng terminal → `CN11 (PC)` → `CN6 (nguồn)` → `SD`.

---

## 3. Hiểu chuỗi Boot 5 tầng trên STM32MP157D-DK1

Khác với vi điều khiển MCU (`STM32G4xx`) chạy thẳng từ Internal Flash, bộ vi xử lý MPU `STM32MP157` **không có Internal Flash chứa OS** mà khởi động qua chuỗi 5 tầng từ bảng phân vùng **GPT** trên thẻ microSD:

```mermaid
flowchart TD
    ROM["1. ROM Code (trong silicon)<br/>Đọc SW1 (BOOT=101) -> tìm phân vùng GPT 'fsbl1'"]
    TFA["2. TF-A BL2 (FSBL — chạy trong 256 KB SYSRAM)<br/>Khởi tạo Clock, PMIC STPMIC1, DDR3L 512 MB<br/>Nạp phân vùng 'fip' lên DDR3L"]
    FIP["3. FIP -> OP-TEE (BL32) & U-Boot (SSBL trên DDR3L)<br/>OP-TEE khởi tạo Secure World + bật CPU1<br/>U-Boot đọc /boot/extlinux/extlinux.conf"]
    KERN["4. Linux Kernel (zImage + .dtb)<br/>Đọc Device Tree (.dtb) nhận diện phần cứng<br/>Mount phân vùng rootfs (ext4)"]
    USER["5. User-space (/sbin/init)<br/>Khởi chạy dịch vụ -> mở ttySTM0 (UART4)<br/>Hiện dấu nhắc đăng nhập: login: root"]

    ROM --> TFA --> FIP --> KERN --> USER
```

**Bố cục phân vùng GPT tiêu chuẩn trên thẻ microSD:**
- `fsbl1` / `fsbl2`: Chứa bản chính và bản dự phòng của **TF-A (BL2)**.
- `fip`: Gói **Firmware Image Package** chứa OP-TEE (`BL32`) + `U-Boot` + DTB của U-Boot.
- `bootfs` *(trên OpenSTLinux)* hoặc thư mục `/boot` trong `rootfs` *(trên Buildroot)*: Chứa `zImage`, file `.dtb`, và `extlinux/extlinux.conf`.
- `rootfs`: Hệ thống tệp gốc Linux (`ext4`).

---

## 4. Cài đặt & Sử dụng Serial Console trên Linux

### 4.1. Cấp quyền cổng Serial (chỉ làm 1 lần duy nhất)
```bash
sudo usermod -aG dialout $USER
```
*(Sau lệnh này cần đăng xuất và đăng nhập lại Linux để nhóm `dialout` có hiệu lực.)*

Kiểm tra thiết bị sau khi cắm `CN11`:
```bash
ls -l /dev/ttyACM*
```

### 4.2. Mở console bằng `minicom` hoặc `picocom`

- **Dùng `minicom`:**
  ```bash
  minicom -D /dev/ttyACM0 -b 115200
  ```
  - **Thoát `minicom`:** Bấm `Ctrl+A`, thả ra rồi bấm `X` → chọn `Yes`.
  - **Khắc phục lỗi gõ phím không ăn trong `minicom`:** Bấm `Ctrl+A` → bấm `O` → chọn **Serial port setup** → bấm **`F`** để chuyển *Hardware Flow Control* thành **`No`** → `Enter` → chọn `Save setup as dfl` (nếu muốn lưu mặc định) → `Exit`.

- **Hoặc dùng `picocom` (gọn nhẹ, không vướng flow control):**
  ```bash
  sudo apt install -y picocom
  picocom -b 115200 /dev/ttyACM0
  ```
  - **Thoát `picocom`:** Bấm `Ctrl+A` rồi `Ctrl+X`.

---

## 5. Phương án A: Nạp ảnh mặc định chính hãng ST (OpenSTLinux Starter Package)

Dùng khi muốn trải nghiệm ảnh Linux chính hãng có đầy đủ log TF-A → OP-TEE → U-Boot → Kernel → OpenSTLinux mà **không cần tự compile**.

> **Khuyến cáo bảo vệ thẻ SD cũ:** Nếu thẻ microSD đi kèm board đang chứa đồ án của lab/khóa trước, hãy dùng **1 thẻ microSD riêng (`>= 8 GB`, khuyên dùng 16–32 GB Class 10)**, hoặc backup thẻ cũ trước khi ghi đè:
> ```bash
> sudo dd if=/dev/sdX of=~/backup_old_sdcard.img bs=4M status=progress
> ```

### Bước 1: Tải và giải nén Starter Package
1. Tải **OpenSTLinux Starter Package** (`en.FLASH-stm32mp1-openstlinux-*.tar.xz`, ~1–1.5 GB) tại trang chính thức của ST:  
   https://www.st.com/en/embedded-software/stm32mp1starter.html
2. Giải nén ra thư mục **ngoài repo Git KLTN** (ví dụ `~/stm32mp1-starter`):
   ```bash
   mkdir -p ~/stm32mp1-starter
   tar xvf ~/Downloads/en.FLASH-stm32mp1-openstlinux-*.tar.xz -C ~/stm32mp1-starter
   ```

### Bước 2: Nạp lên thẻ microSD

#### Cách 1: Dùng đầu đọc thẻ nhớ trên PC Linux (Khuyên dùng — nhanh & ít bước nhất)
1. Chạy script tạo file ảnh `.raw` hoàn chỉnh dành riêng cho `stm32mp157d-dk1`:
   ```bash
   cd ~/stm32mp1-starter/*/images/stm32mp1/scripts
   ls ../flashlayout_st-image-weston/optee/ | grep 157d-dk1
   ./create_sdcard_from_flashlayout.sh ../flashlayout_st-image-weston/optee/FlashLayout_sdcard_stm32mp157d-dk1-optee.tsv
   ```
   Script sẽ tạo ra file `../FlashLayout_sdcard_stm32mp157d-dk1-optee.raw` (~4–5 GB).

2. **Xác định chính xác tên thẻ nhớ (tránh xóa nhầm ổ cứng PC!):**
   - Chạy `lsblk` **trước** khi cắm thẻ SD để ghi nhớ tên ổ cứng máy tính (ví dụ `/dev/nvme0n1` hoặc `/dev/sda`).
   - Cắm thẻ SD vào PC, chạy lại `lsblk` → ổ đĩa **mới xuất hiện** có đúng dung lượng thẻ SD (ví dụ `/dev/sdb` hoặc `/dev/mmcblk0`) chính là đích cần nạp.

3. Gỡ mount phân vùng cũ và ghi ảnh vào **toàn bộ ổ đĩa** (ví dụ `/dev/sdb`, **tuyệt đối KHÔNG ghi vào `/dev/sdb1`**):
   ```bash
   sudo umount /dev/sdb*
   sudo dd if=../FlashLayout_sdcard_stm32mp157d-dk1-optee.raw of=/dev/sdb bs=8M conv=fdatasync status=progress
   sync
   ```
   Chờ lệnh `sync` trả về dấu nhắc shell rồi mới rút thẻ nhớ khỏi PC.

#### Cách 2: Không có đầu đọc thẻ — nạp qua cổng USB-C `CN7` bằng `STM32CubeProgrammer`
1. Cắm thẻ microSD vào khe `CN15` trên board.
2. Gạt `SW1` sang **`BOOT0 = OFF`, `BOOT2 = OFF`** (USB DFU Recovery).
3. Cắm nguồn `CN6` + cắm dây USB-C từ **`CN7` (`USB_OTG`)** vào PC.
4. Dùng `STM32CubeProgrammer` (GUI hoặc CLI) nạp file `FlashLayout_sdcard_stm32mp157d-dk1-optee.tsv`:
   ```bash
   STM32_Programmer_CLI -c port=usb1 -w ../flashlayout_st-image-weston/optee/FlashLayout_sdcard_stm32mp157d-dk1-optee.tsv
   ```
5. Nạp xong tắt nguồn, gạt `SW1` lại **`BOOT0 = ON`, `BOOT2 = ON`** rồi boot bình thường.

---

## 6. Phương án B: Tự build ảnh Buildroot tối thiểu (Chuẩn bị cho Gateway KLTN)

Khi đã quen thao tác boot/log ở Phương án A và muốn chuyển sang **Custom Linux gọn nhẹ cho khóa luận** (~100 MB, kiểm soát 100% kernel/DTS/packages theo [PLAN.md](../architecture/PLAN.md#L365)):

1. Clone Buildroot ra thư mục **ngoài repo Git KLTN** (`~/kltn-buildroot`):
   ```bash
   git clone --depth 1 --branch 2024.02.x https://github.com/buildroot/buildroot.git ~/kltn-buildroot
   cd ~/kltn-buildroot
   make stm32mp157a_dk1_defconfig
   make
   ```
   > **Lưu ý tương thích:** `stm32mp157a_dk1_defconfig` chạy tương thích 100% trên bo mạch chủ `MB1272` của `STM32MP157D-DK1` để test boot lần đầu. Khi làm Task 3.4 (`gateway/linux/`), ta sẽ dùng `BR2_EXTERNAL` + Device Tree riêng `stm32mp157d-dk1-fota.dts` để chạy đủ 800 MHz, tắt `&i2c5` và bật `&m_can1` (`PA11/PA12 AF9`) cho CAN-FD.

2. Nạp file `output/images/sdcard.img` ra thẻ microSD (sau khi kiểm tra đúng `/dev/sdX` bằng `lsblk`):
   ```bash
   sudo umount /dev/sdX*
   sudo dd if=~/kltn-buildroot/output/images/sdcard.img of=/dev/sdX bs=4M conv=fdatasync status=progress
   sync
   ```

---

## 7. Kiểm tra sau khi Boot & Bảng Chẩn đoán Lỗi (Troubleshooting)

### 7.1. Các lệnh kiểm tra nhanh sau khi đăng nhập `root`
```bash
uname -a                  # Phiên bản Linux Kernel & kiến trúc (armv7l)
lsblk                     # Cấu trúc phân vùng GPT thực tế trên thẻ SD (/dev/mmcblk0)
dmesg | head -n 40        # Log khởi động của Kernel
ip -details link show     # Kiểm tra giao diện mạng (eth0, can0 nếu đã bật m_can1)
```

*(Mẹo khi gặp dấu nhắc đếm ngược của **U-Boot**: bấm phím bất kỳ để dừng lại ở `STM32MP>`, thử chạy `mmc part` xem bảng phân vùng GPT hoặc `printenv` xem biến môi trường, rồi gõ `boot` để tiếp tục vào Linux.)*

### 7.2. Bảng tra nhanh "Log dừng ở đâu → Lỗi ở đó"

| Hiện tượng trên Serial Console | Tầng gặp lỗi & Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| **Trắng trơn, 0 ký tự** | Chưa tới TF-A | 1) Kiểm tra đã cắm nguồn `CN6` chưa (chỉ cắm `CN11` sẽ không chạy chip).<br/>2) Kiểm tra `SW1` đã gạt **`ON / ON`** chưa.<br/>3) Kiểm tra thẻ SD có bị ghi nhầm vào `/dev/sdX1` thay vì `/dev/sdX` không.<br/>4) Kiểm tra đúng `/dev/ttyACM0`, baud `115200`, bấm nút **`B2` (`RESET`)**. |
| **Hiện `NOTICE: CPU: STM32MP157...` / `BL2:` rồi dừng** | Lỗi ở **TF-A (FSBL)** | Thường do phân vùng `fip` hỏng, nạp thiếu hoặc nguồn `CN6` sụt áp lúc khởi tạo DDR3L. Đổi củ sạc 5V/3A và kiểm tra lại thẻ SD. |
| **Hiện `U-Boot 202x.xx` rồi rơi về dấu nhắc `STM32MP>`** | TF-A + DDR OK; lỗi ở **U-Boot** | U-Boot không tìm thấy `extlinux.conf`, `zImage` hoặc sai tên file `.dtb` trong phân vùng boot. |
| **Hiện `Starting kernel ...` rồi im re** | Lỗi cấu hình **Kernel / DTB** | Thường do sai tham số `console=ttySTM0,115200` trong `bootargs` hoặc nạp sai file `.dtb`. |
| **Hiện `Kernel panic - Unable to mount root fs`** | Lỗi mount **`rootfs`** | Sai số thứ tự phân vùng `root=/dev/mmcblk0pX` trong `extlinux.conf` hoặc phân vùng `ext4` bị hỏng do rút điện nóng. |
| **Gõ `root` không hiện chữ trên `minicom`** | Lỗi cấu hình **minicom** | Vào `Ctrl+A` → `O` → *Serial port setup* → bấm `F` tắt *Hardware Flow Control* (`No`). |
| **Hiện `login:` và vào được dấu nhắc `#`** | **Boot thành công 100%** | Sẵn sàng test Ethernet, SSH và bước tiếp theo bật `m_can1` CAN-FD. |
