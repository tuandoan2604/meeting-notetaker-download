# Meeting Notetaker

Ứng dụng cho máy Mac giúp biến cuộc họp, bài giảng và video thành ghi chú có cấu trúc.

## Tải về

Mở [trang phát hành mới nhất](https://github.com/tuandoan2604/meeting-notetaker-download/releases/latest) và chọn tệp `.dmg`. Ứng dụng đã được Apple công chứng (notarized).

## Yêu cầu

- Máy Mac chip Apple (M1 trở lên).
- macOS 15 trở lên.
- Khóa API AssemblyAI riêng ([assemblyai.com](https://www.assemblyai.com), dịch vụ tính phí theo mức sử dụng).

## Cách cài

1. Mở tệp `.dmg`.
2. Kéo ứng dụng vào thư mục **Applications**.
3. Mở ứng dụng, vào **Cài đặt** để nhập khóa AssemblyAI.
4. Cho phép quyền **Micro** và **Ghi màn hình** khi macOS hỏi.

## Tính năng

- **Nguồn vào:** ghi âm trực tiếp Google Meet, Zoom, Teams hoặc họp tại phòng; tệp video, âm thanh, PDF, ảnh; Google Drive; YouTube.
- **Ghi chú:** bản chép lời phân biệt người nói, tóm tắt, ý chính, quyết định, việc cần làm, ảnh slide đặt đúng đoạn lời nói.
- **Hỏi đáp AI:** hỏi đáp trên kho ghi chú, câu trả lời có dẫn nguồn.

## Dữ liệu và quyền riêng tư

Ghi chú được lưu trên máy của bạn. Âm thanh, chữ và ảnh slide được gửi tới AssemblyAI để xử lý. Hãy xin phép người tham gia trước khi ghi.

## Phần mềm bên thứ ba

Ứng dụng đi kèm [FFmpeg](https://ffmpeg.org) (giấy phép GPL v3, [mã nguồn](https://ffmpeg.org/download.html), [bản dựng](https://ffmpeg.martin-riedl.de)) và [Deno](https://github.com/denoland/deno) (giấy phép MIT).
