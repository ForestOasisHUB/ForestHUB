# Wolf Client (Fabric 1.21.11)

Client mod cho Minecraft **1.21.11** (Fabric) với menu chủ đề sói, Base Finder và vài tính năng nhỏ.

## Build ra file .jar

### Cách 1: trên máy tính

Yêu cầu: **JDK 21** và có mạng (lần đầu Gradle tải Minecraft + Fabric).

Windows: `gradlew.bat build`
Linux / macOS: `./gradlew build`

File thành phẩm: `build/libs/wolfclient-1.0.0.jar` (không dùng file `-sources.jar`).

### Cách 2: nhờ GitHub build (dùng được trên điện thoại)

1. Tải **toàn bộ nội dung bên trong** thư mục `wolf-client` lên repository, sao cho
   `settings.gradle`, `build.gradle`, `gradlew`, thư mục `src`, `gradle` nằm ở gốc repo
   (hoặc để nguyên cả thư mục `wolf-client`, workflow sẽ tự tìm).
2. Thư mục ẩn `.github/workflows/build.yml` thường bị bỏ sót khi tải lên từ điện thoại.
   Nếu thiếu, vào GitHub: Add file > Create new file, đặt tên `.github/workflows/build.yml`
   rồi dán nội dung file đó vào.
3. Vào tab **Actions**, chạy workflow "Build Wolf Client" (hoặc push một commit mới).
4. Khi xong, mở lần chạy đó, kéo xuống mục **Artifacts**, tải `wolfclient-jar`
   (là file zip, giải nén ra jar).

## Cài đặt

1. Cài Fabric Loader (>= 0.18.0) cho Minecraft 1.21.11.
2. Bỏ `fabric-api` (bản cho 1.21.11) và `wolfclient-1.0.0.jar` vào thư mục `mods`.

## Menu GUI (chủ đề sói)

Bấm **Right Shift** (Shift phải) khi đang chơi để mở menu, bấm lại hoặc Esc để đóng.
Cũng có thể mở bằng lệnh `/wolf gui`. Shift trái vẫn dùng để đi rón rén như bình thường.

Cột trái: bật/tắt Base Finder, chỉnh ngưỡng điểm, xoá danh sách, xuất file, xem base đã tìm thấy.
Cột phải: bật/tắt Fullbright, Auto Sprint, cảnh báo người chơi, và xem người chơi đang ở gần.

## Tính năng

| Tính năng | Mô tả |
|---|---|
| Base Finder | Quét chunk đã tải, chấm điểm theo rương, lò, hopper, giường, shulker... rồi báo toạ độ |
| Xuất base | Ghi danh sách base ra file `wolfclient_bases.txt` trong thư mục game |
| Fullbright | Nhìn rõ trong bóng tối (dùng hiệu ứng Night Vision phía client) |
| Auto Sprint | Tự động chạy nhanh |
| Cảnh báo người chơi | Báo trong chat khi có người vào phạm vi 64 block |

## Lệnh trong game

| Lệnh | Tác dụng |
|---|---|
| `/wolf` | Xem danh sách lệnh |
| `/wolf gui` | Mở menu |
| `/wolf fullbright` | Bật/tắt Fullbright |
| `/wolf sprint` | Bật/tắt Auto Sprint |
| `/wolf alert` | Bật/tắt cảnh báo người chơi |
| `/wolf basefinder` | Bật/tắt tìm base |
| `/wolf basefinder on` / `off` | Bật hoặc tắt |
| `/wolf basefinder list` | Danh sách base đã tìm thấy (gần nhất trước) |
| `/wolf basefinder export` | Xuất danh sách base ra file |
| `/wolf basefinder threshold <điểm>` | Đặt ngưỡng điểm (mặc định 6) |
| `/wolf basefinder clear` | Xoá danh sách |

## Base Finder hoạt động thế nào

Mod quét các chunk đã được tải quanh bạn (trong phạm vi render distance) mỗi 2 giây
và chấm điểm theo số block entity do người chơi đặt. Chunk đạt ngưỡng điểm sẽ được
báo trong chat kèm toạ độ.

Giới hạn: chỉ thấy được chunk mà server đã gửi cho client, nên cần di chuyển
tới gần khu vực cần tìm. Công trình tự nhiên (làng, mỏ, pháo đài...) có thể gây
báo nhầm; tăng ngưỡng điểm nếu gặp nhiều báo nhầm.

## Lưu ý khi dùng trên server

Nhiều server cấm mod hỗ trợ tìm người chơi/base hoặc đổi độ sáng. Hãy kiểm tra luật
server trước khi dùng để tránh bị ban.

## Nếu build lỗi

Phiên bản trong `gradle.properties` (Loom, Loader, Yarn, Fabric API) được lấy từ
các nguồn công khai tại thời điểm tạo project. Nếu Gradle báo không tìm thấy
một phiên bản, hãy vào https://fabricmc.net/develop và thay bằng bản mới nhất
cho 1.21.11.
