# 6. Cơ chế quan trọng nhất: AI có thể tự nhìn và sửa sản phẩm

Những lần Gemini dựng 3D thất bại trước đây cho thấy không thể chỉ chạy Blender script thành công rồi coi task đã hoàn thành.

Chúng ta cần một **Closed-loop Visual Optimization System**.

Ví dụ, khi AI dựng một túi thể thao:

- Render ở góc giống ảnh reference.
- So sánh đường bao túi.
- Kiểm vị trí quai xách.
- Kiểm tỷ lệ chiều rộng, chiều dài, chiều cao.
- Kiểm độ bo tròn.
- Kiểm nang túi có bị méo ở góc khác.
- Phát hiện lỗi.
- Chỉ chỉnh sửa đúng vùng bị lỗi.
- Render lại và regression test.

Nếu thay đổi quai túi mà silhouette tổng thể đang tốt lại bị hỏng, hệ thống phải rollback phiên bản đó.

## **6.1. Ba hệ thống đánh giá độc lập**

| Evaluator       | Nhiệm vụ                                         |
| --------------- | ------------------------------------------------ |
| Geometry Critic | Mesh, normals, topology, tỷ lệ, giao xuyên       |
| Visual Critic   | Silhouette, màu, chi tiết, style, vật liệu       |
| Runtime Critic  | Godot import, animation, FPS, draw calls, bộ nhớ |

Đặc biệt không được để cùng một agent tạo sản phẩm rồi chỉ dựa vào lời tự nhận của agent đó để đánh dấu PASS.

Có thể nghiên cứu thêm differentiable rendering bằng các công cụ như nvdiffrast để biến sai lệch khi render thành tín hiệu tối ưu hóa hình học, thay vì yêu cầu LLM sửa Blender script bằng phỏng đoán. 

## **6.2. Đo độ trung thực thay vì nói "giống 90–95%"**

Silhouette IoU

# **≥ 0.90**

Độ trùng khớp silhouette với góc ảnh đã duyệt.

Landmark error

# **≤ 3%**

Sai lệch các điểm chuẩn theo kích thước asset chiếu lên ảnh.

Color fidelity

# **ΔE00 ≤ 5**

Đề xuất cho vùng màu phẳng dưới điều kiện ánh sáng chuẩn hóa.

Critical mesh defects

# **0**

Không có lỗi mesh nghiêm trọng ảnh hưởng mục đích sử dụng.

Đây là các ngưỡng thử nghiệm ban đầu do tôi đề xuất, **không phải kết quả đo đã đạt được hoặc tiêu chuẩn ngành bắt buộc**.

Ngoài ra có thể dùng:

- LPIPS: đo khoảng cách đặc trưng hình ảnh.
- DINO embeddings: so sánh đặc trưng thị giác.
- Chamfer Distance: dùng khi có mesh tham chiếu thực sự.
- Human preference: đánh giá mù chất lượng tạo hình ở kích thước gameplay.

Các chỉ số sẽ không được gộp thành một điểm tổng duy nhất. Một nhân vật có màu sắc rất chính xác nhưng khuôn mặt bị méo vẫn phải bị đánh trượt.

Và phần chưa từng xuất hiện trong ảnh tham chiếu chỉ có thể được đánh giá là hợp lý hoặc được người thiết kế duyệt, không được tuyên bố chính xác 100%.
