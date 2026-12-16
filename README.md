# iTube: bản cài đặt

iTube là công cụ chạy ngay trên máy tính của bạn, dành cho người làm kênh YouTube: theo dõi chủ đề đang hot, nghiên cứu từ khoá, phân tích kênh đối thủ, lập kế hoạch nội dung; bóc lời thoại (kể cả đọc chữ in sẵn trong hình), dịch, lồng tiếng bằng 10 thứ tiếng (Việt, Anh, Hàn, Nhật, Trung, Indonesia, Tây Ban Nha, Bồ Đào Nha, Pháp, Đức), sửa phụ đề, review phim, làm hàng loạt cả thư mục video, làm thumbnail, cắt Shorts và đăng thẳng lên kênh.

Kho này chỉ chứa bộ cài và hướng dẫn, không có mã nguồn.

## Tải về

Vào mục [**Releases → Latest**](https://github.com/dienmoc86/iTube-releases/releases/latest), kéo xuống phần **Assets**:

| File | Dùng để |
|---|---|
| `iTube-Setup-x.y.z.exe` | Bộ cài cho **Windows 10 / 11** (64-bit), khoảng 90 MB |
| `iTube-x.y.z-macOS-arm64.dmg` | Bản cài cho **Mac chip Apple** (M1, M2, M3, M4..., macOS 11 trở lên), khoảng 120 MB |
| `Huong-dan-cai-dat-va-su-dung-iTube-x.y.z.pdf` | Hướng dẫn cài đặt và sử dụng đầy đủ (đọc bằng trình duyệt hoặc trình xem PDF) |
| `Huong-dan-iTube-1.2.mp4` | Video hướng dẫn khoảng 9 phút |

**Mac chip Apple:** bản mới nhất là 1.4.0, tải `iTube-1.4.0-macOS-arm64.dmg` ở [trang bản 1.4.0](https://github.com/dienmoc86/iTube-releases/releases/tag/v1.4.0) (bản Mac có thể ra sau bản Windows). Mac chip Intel chưa có bản cài ở đây.

**Máy Windows cần có:** Windows 10 hoặc 11 bản 64-bit, trình duyệt Chrome, Edge hoặc Firefox, mạng Internet, ổ đĩa trống khoảng 330 MB cộng chỗ cho video. Không cần cài Python hay ffmpeg: bộ cài có sẵn hết.

**Máy Mac cần có:** Mac chip Apple, macOS 11 trở lên, trình duyệt Safari, Chrome hoặc Firefox, mạng Internet, ổ đĩa trống khoảng 200 MB cộng chỗ cho video. Không cần cài Python. Cần cài ffmpeg một lần (xem bước 4 bên dưới).

## Cài đặt trên Windows

1. Tải `iTube-Setup-x.y.z.exe` ở trên, bấm đúp file đó.
2. Windows hiện khung xanh *"Windows đã bảo vệ máy tính của bạn"*: bấm **Thông tin bổ sung** → **Vẫn chạy**. Khung này hiện vì bộ cài chưa ký số, không phải vì có virus.
3. Bấm **Tiếp**, rồi **Cài đặt**, chờ khoảng nửa phút, bấm **Xong**. iTube tự mở trong trình duyệt sau khoảng 10 giây.

Bộ cài không hỏi quyền quản trị. Lần sau mở iTube bằng biểu tượng trên màn hình hoặc menu Start.

## Cài đặt trên Mac (chip Apple)

1. Tải `iTube-1.4.0-macOS-arm64.dmg` ở [trang bản 1.4.0](https://github.com/dienmoc86/iTube-releases/releases/tag/v1.4.0), bấm đúp file đó, kéo biểu tượng iTube vào thư mục **Applications**.
2. Mở iTube trong Applications. Lần đầu macOS chặn và báo *không xác minh được nhà phát triển*: vào **Cài đặt hệ thống > Quyền riêng tư & Bảo mật**, kéo xuống mục Bảo mật, bấm **Vẫn mở** cạnh dòng nói về iTube. Chỉ làm một lần. Khung này hiện vì app chưa ký số, không phải vì có virus.
3. iTube mở trong trình duyệt, không có cửa sổ riêng. Muốn thoát: vào **Cài đặt > Thoát iTube**.
4. Cài ffmpeg để xử lý video: mở Terminal, gõ `brew install ffmpeg`, chờ xong rồi mở lại iTube. Chưa có Homebrew thì cài ở [brew.sh](https://brew.sh).

Trong file `.dmg` có sẵn file **ĐỌC TRƯỚC** ghi lại các bước này.

## Kích hoạt

Lần đầu mở, iTube hiện màn **Kích hoạt** có **mã máy** của bạn.

1. Bấm **Sao chép** cạnh mã máy, rồi bấm **Nhắn admin qua Telegram** (bot `@itubeboss_bot`).
2. Dán mã máy vào chat với bot và làm theo bot hướng dẫn. Admin duyệt xong, bot gửi key cho bạn.
3. Chép key, dán vào ô **Dán key vào đây** trong iTube, bấm **Kích hoạt**.

Mỗi key gắn với một máy, thường có hạn 12 tháng. Gần hết hạn iTube tự nhắc, bạn gửi lại mã máy cho bot để gia hạn.

## Cập nhật bản mới

**Windows:** tải bộ cài mới ở trên, bấm đúp, bấm **Tiếp**, **Cài đặt** rồi **Xong**. Không cần gỡ bản cũ. Dự án, cài đặt, key và các gói Cài thêm được giữ nguyên.

**Mac:** thoát iTube, tải file `.dmg` mới, kéo iTube vào **Applications** và chọn **Thay thế**. Dự án, cài đặt và key được giữ nguyên.

## Gặp lỗi

Trong iTube mở **Cài đặt > Ứng dụng > Chẩn đoán**, bấm sao chép báo cáo rồi gửi cho admin qua Telegram. Báo cáo không chứa khoá API của bạn.

---

Bộ cài Windows có kèm [FFmpeg](https://ffmpeg.org) (giấy phép GPL). iTube dùng [yt-dlp](https://github.com/yt-dlp/yt-dlp). Bạn tự chịu trách nhiệm về quyền sử dụng video mình làm lại: iTube ghi nguồn, giấy phép và trạng thái xin phép vào từng bản xuất, có mẫu thư xin phép chủ kênh, và không có tính năng lách Content ID.
