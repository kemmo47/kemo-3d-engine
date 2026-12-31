# 1. Nhìn nhận lại bản chất vấn đề

Sau những lần chúng ta thử dựng nhân vật Mầm, thiết kế sân cầu lông và sử dụng nhiều AI khác nhau, tôi cho rằng **chúng ta đang sử dụng sai loại công nghệ cho một phần quan trọng của bài toán**.

Codex, Claude, Gemini hay Antigravity có thể rất giỏi lập trình Blender bằng Python, nhưng khả năng lập trình Blender không đồng nghĩa với khả năng tạo hình của một Senior 3D Artist.

Chúng ta cần phân biệt:

| Năng lực                     | AI Coding Agent                    | AI 3D chuyên dụng                     |
| ---------------------------- | ---------------------------------- | ------------------------------------- |
| Viết Blender Python          | Tốt                                | Không phải trọng tâm                  |
| Hiểu concept art             | Có thể phân tích                   | Có thể học đặc trưng hình ảnh         |
| Suy luận hình khối 3D        | Chủ yếu gián tiếp                  | Trực tiếp thực hiện trên biểu diễn 3D |
| Tái tạo silhouette           | Thiếu ổn định                      | Có khả năng tối ưu theo ảnh           |
| Tạo mesh, UV, texture        | Thông qua lập trình                | Sinh trực tiếp hoặc bán tự động       |
| Rigging và tối ưu game       | Có thể tự động hóa bằng công cụ    | Vẫn cần pipeline chuyên biệt          |
| Đánh giá chất lượng mỹ thuật | Không ổn định nếu thiếu tiêu chuẩn | Cần hệ thống đánh giá độc lập         |

Việc yêu cầu Claude hay Gemini *"hãy đóng vai Senior 3D Artist có 15 năm kinh nghiệm"* có thể cải thiện phương pháp làm việc, nhưng không bổ sung cho chúng năng lực tái tạo hình học 3D mà chúng còn thiếu.

**Tôi đề xuất phát triển một hệ thống có tên tạm thời là Kemo 3D Engine:** một AI chuyên dụng cho sản xuất tài sản 3D stylized, có thể hoạt động độc lập và tích hợp với các IDE AI hiện tại.
