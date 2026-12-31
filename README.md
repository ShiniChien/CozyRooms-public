<img src="anh/bieu-tuong.png" width="96" align="right" alt="">

# Cozy Rooms

Những căn phòng nhỏ để sống chậm. Căn đầu tiên nằm ở tầng mười lăm.

Game chill, nhìn từ sau vai hoặc qua mắt mình: một ngày thong thả trong căn hộ có phòng tập, phòng làm việc, phòng khách kèm bếp, phòng ngủ và vườn sân thượng nhìn ra hồ.
Làm việc, họp, nấu ăn, trồng cây, nuôi thú, tập tành, tự chế robot cho nhà. Không thua, không phạt.

Bấm **M** là đi xe buýt ra phố. Có năm nghề để chọn, mỗi nghề một câu chuyện: kỹ sư AI, bác sĩ mắt, quản lý kho, UI/UX designer, designer. Chỉ muốn dạo chơi thì có công viên ven hồ, làng Willowbrook ở cuối tuyến và ngôi chùa trên đồi.

![Phòng khách nhìn ra sân thượng](anh/phong-khach.jpg)

## Tải về và chơi

**[Tải bản mới nhất](../../releases/latest)**, chọn một file cho máy mình rồi mở. Không cần cài. Muốn thử ngay thì chơi trên trình duyệt ở https://cozy-rooms.onrender.com.

| Máy | File | Mở |
|---|---|---|
| Windows 10, 11 | `…-windows-x64.exe` | Bấm đúp. Windows cảnh báo thì chọn *More info*, *Run anyway* |
| Ubuntu 22.04 trở lên | [bản 0.1.24](https://github.com/ShiniChien/CozyRooms-public/releases/tag/v0.1.24) | Tệp `…-ubuntu-x64.tar.gz`. Giải nén, mở `cozy-rooms`, hoặc `./cozy-rooms` trong Terminal |
| macOS 11 trở lên | [bản 0.1.13](https://github.com/ShiniChien/CozyRooms-public/releases/tag/v0.1.13) | Bản mới cho Mac tạm nghỉ, sẽ quay lại sau. Giải nén, mở `Cozy Rooms`. Lần đầu bị chặn thì vào System Settings, Privacy & Security, bấm *Open Anyway* |

Lần đầu mở, game tự tải phần căn hộ, khoảng 58 MB, xong là vào nhà. Phần của nghề bạn chọn tải tiếp trong lúc chơi, từ 18 tới 62 MB tuỳ nghề. Đứt mạng thì tải tiếp chỗ đang dở.
Vào nhà lần đầu, game hỏi tên, email và mật khẩu để tạo tài khoản, sau này máy khác đăng nhập là thấy đúng căn nhà ấy. Đang mất mạng thì vẫn chơi được, nhà nằm trên máy bạn.
Cảnh báo xuất hiện vì game chưa có chữ ký trả phí. Muốn kiểm tra file tải về có nguyên vẹn không thì so với `SHA256SUMS.txt` ở cùng trang.

### Tải bằng trình tải riêng

Dữ liệu của game là các tệp rời, nên trình tải nhiều luồng nào cũng dùng được:

1. Tải file game và các tệp `nha-*.wasm` ở cùng trang. Thêm các tệp của nghề bạn chọn theo bảng *Gói tải về* bên dưới.
2. Để tất cả chung một thư mục rồi mở game. Đủ tệp là vào nhà ngay, không cần mạng.

Đang trong game thì mở Tab, *Gói tải về*: có nút chép link những tệp còn thiếu, kéo tệp vào cửa sổ game cũng được. macOS nên dùng cách này, vì máy hay chuyển app mới tải sang chỗ khác khi mở.

Máy cần card đồ hoạ chạy OpenGL 3.3, gần như máy nào từ 2012 về sau cũng có. Card tích hợp chơi được, game tự chọn mức đồ hoạ.

Hai mục "Source code" ở cuối mỗi bản phát hành do GitHub tự thêm, bên trong chỉ có trang giới thiệu này.

## Gói tải về

Trong game, Tab, *Gói tải về*: xem gói nào có rồi, từng tệp đang tới đâu, tạm dừng, tải tiếp, xoá cho nhẹ máy, kiểm tra tệp có hỏng không.

| Gói | Tệp | Có gì |
|---|---|---|
| Căn hộ | `nha-*` | Ánh sáng, tiếng động, giọng nói, ảnh. Luôn cần, 58 MB |
| Kỹ sư AI / ML | `ai-*`, `bakery-*`, `depot-*`, `library-*`, `office-*` | Sáu chương đầu và bốn nơi trong phố, 62 MB |
| Ba hướng sau ngã rẽ | `nc-*`, `ops-*`, `app-*` | Nghiên cứu mô hình, MLOps, AI ứng dụng, mỗi hướng 2 tới 3 MB |
| Bác sĩ mắt | `eye-*`, `clinic-*` | Truyện và phòng khám, 18 MB |
| Quản lý kho | `store-*`, `works-*` | Truyện và bãi vật liệu, 20 MB |
| UI/UX Designer | `design-*`, `loft-*` | Truyện và xưởng áp mái, 20 MB |
| Designer | `print-*`, `press-*` | Truyện và xưởng in, 19 MB |
| Willow Park | `park-*` | Công viên bên hồ, 27 MB |
| Làng Willowbrook | `lang-*` | Giọng nói của người làng, 2 MB. Không có vẫn tới làng được |

Game giữ gói trong thư mục `goi`, cạnh các ô lưu. Xoá gói thì ô lưu vẫn còn.

## Ô lưu nằm ở đâu

| Máy | Thư mục |
|---|---|
| Windows | `%APPDATA%\CozyRooms` |
| Ubuntu | `~/.local/share/cozy-rooms` |
| macOS | `~/Library/Application Support/CozyRooms` |

Có bản mới thì màn chọn nhà hiện một nút dẫn tới trang tải. Lên bản mới thì thay file game, ô lưu và các gói giữ nguyên. Muốn chuyển máy thì đăng nhập cùng tài khoản, hoặc chép thư mục trên sang.

## Phím chính

| Phím | Việc |
|---|---|
| WASD, Shift, Ctrl | Đi, đi nhanh, cúi |
| Chuột hoặc phím mũi tên | Nhìn |
| **V** | Đổi góc nhìn: từ sau vai, hoặc qua mắt mình |
| **F** | Tương tác với thứ đang nhìn |
| **Q** | Quay lại, cất đồ, việc phụ |
| **E** | Giữ để đùa với người đứng trước mặt |
| M | Bản đồ, đi xe buýt |
| Tab | Menu và cài đặt |
| Esc | Lùi một bước, đứng dậy |
| F11 | Toàn màn hình |
| F8 | Gửi góp ý, kèm ảnh màn hình |

Danh sách đầy đủ hiện trong menu của game.

## Chơi cùng bạn

Mở cửa nhà ra là hành lang với bốn căn cùng dãy. Một người mở dãy (**Tab**, **Chơi cùng bạn**), gửi link, tối đa ba người nữa dọn vào: gõ cửa sang nhà nhau, tặng quà, đánh cờ caro, viết bảng tin.
Bạn bè mở link bằng trình duyệt trên máy tính là vào được. Có link qua máy chủ Cozy Rooms, link cho cùng Wi-Fi và link qua đường hầm miễn phí. Mọi người nên dùng cùng một phiên bản.

## Góp ý, báo lỗi

Trong game, bấm **F8** ở bất kỳ màn nào: game chụp lại màn hình, bạn vẽ lên ảnh, viết vài dòng rồi gửi. Không vào được game thì viết ở mục [Issues](../../issues): máy bạn dùng, phiên bản game (dòng nhỏ trong menu), việc đang làm lúc bị lỗi, kèm ảnh nếu có.

## Ghi công

Font Be Vietnam Pro và JetBrains Mono (giấy phép OFL). Giọng nói: [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) của Phạm Nguyễn Ngọc Bảo (Apache-2.0).

Phim trên ti vi của Blender Foundation (studio.blender.org), giấy phép CC BY: *Big Buck Bunny*, *Caminandes*, *Glass Half*, *HERO*, *Spring*, *Sintel*, *The Daily Dweebs*… Giải mã hình bằng [openh264](https://github.com/cisco/openh264) (BSD 2-Clause).

Băng game trong app Cartridges là của cộng đồng [WASM-4](https://wasm4.org) (mặc định CC BY-NC-SA 4.0), tên tác giả hiện trên từng băng. Phông chữ của máy lấy từ WASM-4 (ISC).

Nhạc trong Nightingale Theatre: chín bản thu thật từ 1907 tới 1923 (Enrico Caruso, Nellie Melba, King Oliver…), lấy từ bộ [Public-Domain-Music](https://huggingface.co/datasets/SoundSafari/Public-Domain-Music), CC0. Hai bài *Tiger Rag* và *Kitten on the Keys* có thể vẫn còn quyền tác giả ở châu Âu.

Tiếng động ghi âm thật: [BigSoundBank](https://bigsoundbank.com) của Joseph Sardin và bộ *100 CC0 SFX* trên [OpenGameArt](https://opengameart.org), đều CC0.
