<img src="anh/bieu-tuong.png" width="96" align="right" alt="">

# Cozy Rooms

Những căn phòng nhỏ để sống chậm. Căn đầu tiên nằm ở tầng mười lăm.

Game chill góc nhìn thứ nhất: một ngày ở nhà của lập trình viên, trong căn hộ có phòng tập, phòng làm việc, phòng khách kèm bếp, phòng ngủ và vườn sân thượng nhìn ra hồ.
Làm việc, họp, nấu ăn, trồng cây, nuôi thú, tập tành, tự chế robot cho nhà. Không thua, không phạt.

![Phòng khách nhìn ra sân thượng](anh/phong-khach.jpg)

## Tải về và chơi

**[Tải bản mới nhất](../../releases/latest)**, chọn một file cho máy mình rồi mở. Không cần cài, không cần tài khoản.

| Máy | File | Mở |
|---|---|---|
| Windows 10, 11 | `…-windows-x64.exe` | Bấm đúp. Windows cảnh báo thì chọn *More info*, *Run anyway* |
| Ubuntu 22.04 trở lên | [bản 0.1.13](https://github.com/ShiniChien/CozyRooms-public/releases/tag/v0.1.13) | Bản mới cho Ubuntu tạm nghỉ, sẽ quay lại sau. Giải nén, mở `cozy-rooms`, hoặc `./cozy-rooms` trong Terminal |
| macOS 11 trở lên | [bản 0.1.13](https://github.com/ShiniChien/CozyRooms-public/releases/tag/v0.1.13) | Bản mới cho Mac tạm nghỉ, sẽ quay lại sau. Giải nén, mở `Cozy Rooms`. Lần đầu bị chặn thì vào System Settings, Privacy & Security, bấm *Open Anyway* |

Lần đầu mở, game tự tải khoảng 114 MB dữ liệu, bốn tệp cùng lúc, đứt mạng thì tải tiếp chỗ đang dở.
Cảnh báo xuất hiện vì game chưa có chữ ký trả phí. Muốn kiểm tra file tải về có nguyên vẹn không thì so với `SHA256SUMS.txt` ở cùng trang.

### Tải bằng trình tải riêng

Dữ liệu của game là các tệp rời, nên trình tải nhiều luồng nào cũng dùng được:

1. Tải file game và các tệp `nha-*.wasm`, `ai-*.wasm` ở cùng trang. `nc-*`, `ops-*`, `app-*` là ba hướng rẽ, `park-*` là công viên để đi dạo, `lang-*` là giọng nói của người làng Willowbrook, cần thì lấy.
2. Để tất cả chung một thư mục rồi mở game. Đủ tệp là vào nhà ngay, không cần mạng.

Đang trong game thì mở Tab, *Gói tải về*: có nút chép link những tệp còn thiếu, kéo tệp vào cửa sổ game cũng được. macOS nên dùng cách này, vì máy hay chuyển app mới tải sang chỗ khác khi mở.

Máy cần card đồ hoạ chạy OpenGL 3.3, gần như máy nào từ 2012 về sau cũng có. Card tích hợp chơi được, game tự chọn mức đồ hoạ.

Hai mục "Source code" ở cuối mỗi bản phát hành do GitHub tự thêm, bên trong chỉ có trang giới thiệu này.

## Gói tải về

Trong game, Tab, *Gói tải về*: xem gói nào có rồi, từng tệp đang tới đâu, tạm dừng, tải tiếp, xoá cho nhẹ máy, kiểm tra tệp có hỏng không.

| Gói | Có gì |
|---|---|
| Căn hộ | Ánh sáng, tiếng động, giọng nói, ảnh. Luôn cần |
| Kỹ sư AI / ML | Nghề đầu tiên, tới tận ngã rẽ |
| Nghiên cứu mô hình, MLOps, Kỹ sư AI ứng dụng | Ba hướng sau ngã rẽ, mỗi hướng một gói 2 tới 3 MB |

Game giữ gói trong thư mục `goi`, cạnh các ô lưu. Xoá gói thì ô lưu vẫn còn.

## Ô lưu nằm ở đâu

| Máy | Thư mục |
|---|---|
| Windows | `%APPDATA%\CozyRooms` |
| Ubuntu | `~/.local/share/cozy-rooms` |
| macOS | `~/Library/Application Support/CozyRooms` |

Có bản mới thì màn chọn nhà hiện một nút dẫn tới trang tải. Lên bản mới thì thay file game, ô lưu và các gói giữ nguyên. Muốn chuyển máy thì chép thư mục trên sang.

## Phím chính

| Phím | Việc |
|---|---|
| WASD, Shift, Ctrl | Đi, đi nhanh, cúi |
| Chuột hoặc phím mũi tên | Nhìn |
| E / Q | Tương tác / hành động phụ |
| Tab | Menu và cài đặt |
| Esc | Lùi một bước, đứng dậy |
| F hoặc F11 | Toàn màn hình |

Danh sách đầy đủ hiện trong menu của game.

## Chơi cùng bạn

Mở cửa nhà ra là hành lang với bốn căn cùng dãy. Một người mở dãy (**Tab**, **Chơi cùng bạn**), gửi link, tối đa ba người nữa dọn vào: gõ cửa sang nhà nhau, tặng quà, đánh cờ caro, viết bảng tin.
Có link cho cùng Wi-Fi và link qua Internet bằng đường hầm miễn phí. Mọi người nên dùng cùng một phiên bản.

## Góp ý, báo lỗi

Viết ở mục [Issues](../../issues): máy bạn dùng, phiên bản game (dòng nhỏ trong menu), việc đang làm lúc bị lỗi, kèm ảnh nếu có.

## Ghi công

Font Be Vietnam Pro và JetBrains Mono (giấy phép OFL). Giọng nói: [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) của Phạm Nguyễn Ngọc Bảo (Apache-2.0).

Phim trên ti vi của Blender Foundation (studio.blender.org), giấy phép CC BY: *Big Buck Bunny*, *Caminandes*, *Glass Half*, *HERO*, *Spring*, *Sintel*, *The Daily Dweebs*… Giải mã hình bằng [openh264](https://github.com/cisco/openh264) (BSD 2-Clause).

Băng game trong app Máy băng là của cộng đồng [WASM-4](https://wasm4.org) (mặc định CC BY-NC-SA 4.0), tên tác giả hiện trên từng băng. Phông chữ của máy lấy từ WASM-4 (ISC).

Tiếng động ghi âm thật: [BigSoundBank](https://bigsoundbank.com) của Joseph Sardin và bộ *100 CC0 SFX* trên [OpenGameArt](https://opengameart.org), đều CC0.
