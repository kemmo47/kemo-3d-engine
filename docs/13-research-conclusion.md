# 13. Kết luận và đề xuất chốt hướng R&D

Kiến trúc đề xuất

# **Kemo 3D Engine**

Local-first · AI-assisted 3D production

**Director**

Ollama + Vision LLM

**Generator**

Pixal3D + TRELLIS.2 + Procedural Blender

**Critic**

Visual, Geometry và Runtime Validation

**Integration**

MCP + REST API

**Mục tiêu dài hạn**

Kemo3D-Stylized-v1

Foundation model được chuyên môn hóa bằng dataset riêng.

Theo góc nhìn của tôi, chúng ta hoàn toàn có thể tiến xa hơn việc sử dụng Claude hay Gemini như một 3D Artist.

Nhưng lợi thế cạnh tranh thực sự sẽ không nằm ở việc tạo thêm một model biết viết Blender Python. Nó sẽ nằm ở ba yếu tố:

1. **Foundation model thực sự hiểu và sinh được hình học 3D.**
2. **Hệ thống kiểm soát chất lượng có khả năng nhận biết sai lệch và sửa lỗi.**
3. **Dataset và art direction riêng của Kemo Studio được tích lũy qua từng lần sản xuất.**

Tôi đặc biệt muốn kiểm chứng **Pixal3D multi-view**, vì đây là hướng nghiên cứu có liên quan trực tiếp đến vấn đề bám sát ảnh reference mà chúng ta đã gặp nhiều lần.

Nghiên cứu trên hiện mới hoàn thành ở mức khảo sát công nghệ và thiết kế kiến trúc. Tôi chưa chạy inference, chưa tạo model mới và chưa chứng minh bất kỳ ứng viên nào đạt chất lượng tương đương hình ảnh 3D mục tiêu của bạn.

**Bước tiếp theo nên là thực hiện Phase 0 — xây dựng phòng thí nghiệm 2D-to-3D và benchmark đối chứng bằng chính các asset Just Badminton. Chỉ sau khi nhìn thấy kết quả thật, chúng ta mới chốt nền tảng để phát triển model riêng, tránh lặp lại sai lầm đầu tư quá nhiều thời gian vào một phương pháp dựng hình chưa được chứng minh.**
