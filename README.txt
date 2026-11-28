GÓI SCRIPThook GTA V iOS - BẢN TIẾNG VIỆT
======================================

CÀI ĐẶT
Nhập nguyên tệp ZIP này bằng nút IMPORT MOD (NHẬP MOD) tại Trình khởi chạy > Mods.
Gói được cài vào thư mục mods với tên "scripthook". Công tắc của gói sẽ bật/tắt các
thành phần bên dưới khi khởi động ứng dụng lần tiếp theo.
Các thành phần native do chính ứng dụng cung cấp; không được nạp nếu không có gói này.

TÍNH NĂNG

1. Script Hook và Menyoo
   - Cung cấp API ScriptHookV cho plugin và Menyoo, công cụ mod của MAFINS
     được hihellohejo chuyển sang iOS.
   - Mở Menyoo bằng RB + D-pad trái (tay cầm), F8 (bàn phím), hoặc
     Trainer > Add-ons > Menyoo (Huấn luyện viên > Tiện ích bổ sung > Menyoo).
   - Cảm ứng: chạm mục để chọn; khi chỉnh số, chạm bên phải số để tăng,
     chạm ngay bên trái để giảm; vuốt để cuộn; chạm tiêu đề hoặc dùng hai ngón
     để quay lại.
   - Tệp menyooStuff/Language/Vietnamese.json chứa bản dịch các nhãn Menyoo.
     Đã đặt language=Vietnamese trong menyooStuff/menyooConfig.ini.
     Bản dịch là văn bản giao diện, không thay đổi mã chạy hoặc phím điều khiển.

2. Mod .NET (ScriptHookVDotNet 2 và 3)
   - Chọn IMPORT SCRIPT (NHẬP SCRIPT) trên trang Mods để nhập tệp .zip hoặc
     .dll của mod từ gta5-mods. Mod được đặt trong thư mục scripts và chạy
     cùng trò chơi.
   - Đã có NativeUI và LemonUI (các thư viện menu nhiều mod sử dụng).
   - Trên máy có RAM dưới 6 GB, mod .NET mặc định tắt. Muốn bật dù vậy,
     hãy tạo tệp rỗng posthook/dotnet-small-device trong thư mục này.
   - MissionMakerPlayable hỗ trợ Mission Maker. Danh sách Play Missions chỉ
     hiển thị nhiệm vụ có đủ nhân vật, phương tiện và vật thể đang có trong game.
     Danh sách Load Mission của trình chỉnh sửa vẫn liệt kê mọi nhiệm vụ.
     Một số nhiệm vụ cần dữ liệu DLC GTA Online.
     Nhật ký: posthook/missionmaker-playable.log.
     Không cài Mission Maker thì thư viện này không làm gì.

3. Mod .asi Windows (Script Hook V, C++)
   - Dùng IMPORT SCRIPT hoặc chép vào thư mục scripts của gói.
   - Mod .asi chạy qua trình thông dịch bên trong ứng dụng.
     Những chức năng yêu cầu vá trực tiếp bộ nhớ bản GTA V PC sẽ không chạy.

4. MetalShade
   - Bộ hiệu ứng đồ họa của hihellohejo: tăng độ nét CAS, màu sắc, độ rực,
     viền tối, giảm phân dải màu, che khuất môi trường (AO), bloom và ánh sáng.
   - Mặc định tắt. Bật bằng Trainer > Add-ons > MetalShade,
     hoặc chạm đúp bằng ba ngón tay khi đang chơi.

5. Điều khiển nhiệt và thu gọn mod
   - Trang Mods có IMPORT SCRIPT và AUTO HEAT (TỰ ĐỘNG GIẢM NHIỆT).
   - AUTO HEAT mặc định tắt. Khi bật, nếu máy quá nóng, ứng dụng sẽ tạm
     dừng bloom, hiệu ứng hơi nóng và AO của MetalShade; nếu cần sẽ
     giới hạn tốc độ khung hình ở 30 FPS cho tới khi máy mát trở lại.
   - SHRINK MOD (THU GỌN MOD) là công cụ của posthook để tạo bản sao
     nhỏ hơn hoặc đã sửa của gói mod lớn. Nút này mặc định bị ẩn.
     Tạo tệp rỗng posthook/shrink-mod để hiển thị.

CẤU TRÚC TỆP
  menyooStuff/: cấu hình Menyoo, trang phục, xe và bản đồ Spooner đã lưu.
  scripts/: mod .NET, .asi và cấu hình; có thể quản lý trong Trainer > Add-ons > Mods.
  dotnet/: runtime và thư viện ScriptHookVDotNet.
  posthook/: nhật ký lỗi, công tắc chức năng.
  metalshade.ini: cấu hình MetalShade (nếu ứng dụng/gói có tệp này).
  Logs/posthook.log: nhật ký chạy trong thư mục Logs của ứng dụng.

NGÔN NGỮ
  Gói đã được Việt hóa 234 nhãn có trong từ điển Menyoo gốc kèm theo.
  Các nhãn phát sinh từ game, từ mã biên dịch hoặc từ mod bên thứ ba không
  có khóa tương ứng có thể vẫn hiện bằng tiếng Anh.
  Phông chữ chuẩn được ưu tiên cho nội dung tiếng Việt; khả năng hiển thị
  đầy đủ dấu tiếng Việt còn phụ thuộc bộ phông tích hợp trong bản GTA V iOS.

TÁC GIẢ VÀ GIẤY PHÉP
  posthook 3.4 (MetalShade, Script Hook, .NET host và bridge): hihellohejo.
  Menyoo: MAFINS (GPLv3, mã nguồn kèm thay đổi iOS nằm trong các bản phát hành
  của dự án port); ScriptHookVDotNet: giấy phép zlib.
  .NET runtime: Microsoft (MIT); NativeUI: Guad (MIT);
  LemonUI (MIT); Blink: Justine Tunney (ISC);
  lớp Windows của 5-star-port cho mod .asi (MIT).
  Xem thư mục licenses/ để đọc các giấy phép gốc.
