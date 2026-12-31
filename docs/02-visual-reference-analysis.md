# 2. Phân tích ba hình ảnh bạn cung cấp

Dựa trên những gì có thể quan sát trực tiếp, khoảng cách chất lượng giữa bản hiện tại và bản mong muốn không đơn thuần nằm ở số lượng polygon.

[Cartoonish Badminton Court by Animatics_Store | 3DOcean](https://images.openai.com/static-rsc-4/cWY11M1xXBiGdtPUkSoAXyQcnzhIz9QulCgnf3pWv3Mjuwh0lQoIrnue7u69vdFvvmqGisBWLZRC9YfTOh1bqXl2tvSD6YIhOuQnYn8GC6FW1V9xnlaPMgTiBOzZHxg53OX-NJUfXqaMQ7sw1mtk2XHQ7LjkayBiIfuba3iH05A?purpose=inline)

**Ảnh 1 — Bản Gemini hiện tại**

Có bố cục sân và các nhóm vật thể cơ bản. Tuy nhiên, rèm, túi, khán giả, ánh sáng và kiến trúc chưa thể hiện đầy đủ đặc trưng của concept.

Ảnh minh họa bên cạnh chỉ dùng để diễn giải loại tài sản, không phải ảnh gốc của bạn.

**Ảnh 2 — Concept 2D**

Có ngôn ngữ tạo hình rất rõ: sân cầu lông khu phố Việt Nam, nhân vật chibi có cá tính, gạch thông gió hình hoa, cửa sắt, ghế gỗ, rèm xanh và ánh nắng cuối ngày.

**Ảnh 3 — Chất lượng 3D mục tiêu**

Giữ được tinh thần concept nhưng bổ sung độ nổi khối, độ sâu vật liệu, tiếp xúc bóng đổ, nếp gấp và các chi tiết tạo cảm giác không gian tự nhiên.

Những nhóm vấn đề cần xử lý riêng:

| Thành phần       | Bản hiện tại                | Hướng cần cải thiện                                |
| ---------------- | --------------------------- | -------------------------------------------------- |
| Rèm cuối sân     | Mặt phẳng tối, ít chi tiết  | Hình học nếp vải, shading mềm                      |
| Túi thể thao     | Khối hộp đơn giản           | Bo góc, quai xách, đường may                       |
| Khán giả         | Tạo hình và tư thế đơn giản | Nhận diện riêng, tóc, trang phục, pose tự nhiên    |
| Cửa và thông gió | Có bố cục                   | Độ sâu thực, cấu kiện chính xác                    |
| Ánh sáng         | Tối và thiếu phân lớp       | Ánh sáng có hướng, bounce light, contact shadow    |
| Vật liệu         | Màu bề mặt đơn giản         | Texture stylized tinh tế, roughness phù hợp        |
| Tổng thể         | Dựng được các vật thể       | Hướng đến một cảnh quan có art direction nhất quán |

Điểm đáng chú ý: **ảnh 3 không chỉ đẹp nhờ geometry tốt hơn, mà còn nhờ toàn bộ quá trình look development.** Do đó nếu chỉ tìm một model chuyển ảnh thành GLB, chúng ta chưa giải quyết triệt để vấn đề.

Ngoài ra, ảnh 3 chưa phải bằng chứng về một scene 3D thực sự có topology tốt, rigging hoặc khả năng chạy trong Godot. Nó cần được xem là chuẩn chất lượng thị giác.
