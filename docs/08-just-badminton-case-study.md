# 8. Phương án riêng cho sân cầu lông Just Badminton

Tôi đề xuất không dựng lại toàn bộ sân ngay lập tức. Hãy biến scene hiện tại thành một bài benchmark đối chứng.

Sơ đồ phân rã asset để nghiên cứu, không phải scene 3D mới đã dựng.

| Nhóm              | Phương pháp dự kiến           | Kết quả cần đạt                      |
| ----------------- | ----------------------------- | ------------------------------------ |
| 1. Rèm            | Procedural mesh               | Nếp vải tự nhiên, bề mặt mềm         |
| 2. Gạch thông gió | Geometry Nodes                | Chi tiết lặp chính xác, có chiều sâu |
| 3. Cửa sắt        | Procedural mesh               | Cấu trúc chỉnh sửa được              |
| 4. Khán giả       | Multi-view AI + character rig | Tạo hình riêng, pose tự nhiên        |
| 5. Túi thể thao   | Pixal3D/TRELLIS.2             | Hình khối, quai, đường may           |
| 6. Sân cầu lông   | Procedural + shader           | Giữ nguyên các ràng buộc gameplay    |

Sau khi lần lượt đạt từng nhóm mới tiến hành scene assembly, lighting và final look development.

**Không thay đổi camera gameplay, physics, hitbox hoặc các quy tắc đánh cầu đã được chốt chỉ để cải thiện hình ảnh.** Nếu cần thay đổi camera, đó phải là một quyết định thiết kế riêng được duyệt.
