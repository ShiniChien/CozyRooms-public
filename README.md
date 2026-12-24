<img src="anh/bieu-tuong.png" width="96" align="right" alt="">

# Cozy Rooms

Những căn phòng nhỏ để sống chậm. Căn đầu tiên nằm ở tầng mười lăm.

Game chill góc nhìn thứ nhất: một ngày ở nhà của lập trình viên, trong căn hộ có phòng tập, phòng làm việc, phòng khách kèm bếp, phòng ngủ và vườn sân thượng nhìn ra hồ.
Làm việc, họp, nấu ăn, trồng cây, nuôi thú, tập tành, tự chế robot cho nhà. Không thua, không phạt.

![Phòng khách nhìn ra sân thượng](anh/phong-khach.jpg)

## Tải về và chơi

**[Tải bản mới nhất](../../releases/latest)**, chọn file cho máy mình, giải nén ra một thư mục rồi mở game. Không cần cài, không cần tài khoản.

| Máy | File nén | Mở |
|---|---|---|
| Windows 10, 11 | `…-windows-x64.zip` | `Cozy Rooms.exe`. Windows cảnh báo thì chọn *More info*, *Run anyway* |
| Ubuntu 22.04 trở lên | `…-ubuntu-x64.tar.gz` | `cozy-rooms`, hoặc `./cozy-rooms` trong Terminal |
| macOS 11 trở lên | `…-macos-universal.zip` | `Cozy Rooms`. Lần đầu bị chặn thì vào System Settings, Privacy & Security, bấm *Open Anyway* |

Cảnh báo xuất hiện vì game chưa có chữ ký trả phí. Muốn kiểm tra file tải về có nguyên vẹn không thì so với `SHA256SUMS.txt` ở cùng trang.

Ai muốn có biểu tượng trong menu và nút gỡ cài đặt thì dùng bộ cài: `-setup.exe`, `.deb` hoặc `.dmg`.
Máy cần card đồ hoạ chạy OpenGL 3.3, gần như máy nào từ 2012 về sau cũng có. Card tích hợp chơi được, game tự chọn mức đồ hoạ.

Hai mục "Source code" ở cuối mỗi bản phát hành do GitHub tự thêm, bên trong chỉ có trang giới thiệu này.

## Gói mở rộng

Nghề Kỹ sư AI / ML có sẵn trong bản cài, tới tận ngã rẽ. Từ đó mỗi hướng là một gói nhỏ: Nghiên cứu mô hình, MLOps, AI ứng dụng, có chương mới, người mới, giọng nói và cách làm việc riêng. Chọn hướng trên *Lộ trình*, hoặc bấm tải ở Tab, *Gói mở rộng*; game tự tải và kiểm tra, không phải tải tay.
Gói nằm trong thư mục `goi`, cạnh các ô lưu. Xoá gói thì ô lưu vẫn còn.

## Ô lưu nằm ở đâu

| Máy | Thư mục |
|---|---|
| Windows | `%APPDATA%\CozyRooms` |
| Ubuntu | `~/.local/share/cozy-rooms` |
| macOS | `~/Library/Application Support/CozyRooms` |

Lên bản mới thì thay thư mục game cũ, ô lưu giữ nguyên. Muốn chuyển máy thì chép thư mục trên sang.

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
