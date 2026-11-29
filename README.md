# iTube: bản cài đặt

iTube là công cụ chạy ngay trên máy tính của bạn, dành cho người làm kênh YouTube: theo dõi chủ đề đang hot, nghiên cứu từ khoá, phân tích kênh đối thủ, lập kế hoạch nội dung; bóc lời thoại, dịch, lồng tiếng Việt (và Anh, Hàn, Nhật, Trung), sửa phụ đề, review phim, làm thumbnail, cắt Shorts và đăng thẳng lên kênh.

Kho này chỉ chứa bộ cài và hướng dẫn, không có mã nguồn.

## Tải về

Vào mục [**Releases → Latest**](https://github.com/dienmoc86/iTube-releases/releases/latest), kéo xuống phần **Assets**:

| File | Dùng để |
|---|---|
| `iTube-Setup-x.y.z.exe` | Bộ cài cho **Windows 10 / 11** (64-bit), khoảng 90 MB |
| `Huong-dan-cai-dat-va-su-dung-iTube-x.y.z.pdf` | Hướng dẫn cài đặt và sử dụng đầy đủ (đọc bằng trình duyệt hoặc trình xem PDF) |
| `Huong-dan-iTube-1.2.mp4` | Video hướng dẫn khoảng 9 phút |

Bản macOS sẽ có sau.

**Máy cần có:** Windows 10 hoặc 11 bản 64-bit, trình duyệt Chrome, Edge hoặc Firefox, mạng Internet, ổ đĩa trống khoảng 330 MB cộng chỗ cho video. Không cần cài Python hay ffmpeg: bộ cài có sẵn hết.

## Cài đặt trên Windows

1. Tải `iTube-Setup-x.y.z.exe` ở trên, bấm đúp file đó.
2. Windows hiện khung xanh *"Windows đã bảo vệ máy tính của bạn"*: bấm **Thông tin bổ sung** → **Vẫn chạy**. Khung này hiện vì bộ cài chưa ký số, không phải vì có virus.
3. Bấm **Cài đặt**, chờ khoảng nửa phút, bấm **Xong**. iTube tự mở trong trình duyệt sau khoảng 10 giây.

Bộ cài không hỏi quyền quản trị. Lần sau mở iTube bằng biểu tượng trên màn hình hoặc menu Start.

## Kích hoạt

Lần đầu mở, iTube hiện màn **Kích hoạt** có **mã máy** của bạn.

1. Bấm **Sao chép** cạnh mã máy, rồi bấm **Nhắn admin qua Telegram** (bot `@itubeboss_bot`).
2. Dán mã máy vào chat với bot và làm theo bot hướng dẫn. Admin duyệt xong, bot gửi key cho bạn.
3. Chép key, dán vào ô **Dán key vào đây** trong iTube, bấm **Kích hoạt**.

Mỗi key gắn với một máy, thường có hạn 12 tháng. Gần hết hạn iTube tự nhắc, bạn gửi lại mã máy cho bot để gia hạn.

## Cập nhật bản mới

Tải bộ cài mới ở trên, bấm đúp, bấm **Cài đặt** rồi **Xong**. Không cần gỡ bản cũ. Dự án, cài đặt, key và các gói Cài thêm được giữ nguyên.

## Gặp lỗi

Trong iTube mở **Cài đặt > Ứng dụng > Chẩn đoán**, bấm sao chép báo cáo rồi gửi cho admin qua Telegram. Báo cáo không chứa khoá API của bạn.

---

iTube có kèm [FFmpeg](https://ffmpeg.org) (giấy phép GPL) và dùng [yt-dlp](https://github.com/yt-dlp/yt-dlp). Bạn tự chịu trách nhiệm về quyền sử dụng video mình làm lại: iTube ghi nguồn, giấy phép và trạng thái xin phép vào từng bản xuất, có mẫu thư xin phép chủ kênh, và không có tính năng lách Content ID.
