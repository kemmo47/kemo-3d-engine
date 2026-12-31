# 11. Roadmap nghiên cứu và phát triển

Tôi không muốn chúng ta lại rơi vào vòng lặp của dự án Mầm trước đây: dựng rất nhiều phiên bản nhưng không có tiêu chí xác định khi nào phương pháp đang đi sai hướng.

## **Phase 0 — Research & Benchmark**



Bắt đầu tại đây

 Ước tính 3–5 ngày R&D



- Xây dựng bộ reference cố định.
- Phân loại asset theo độ phức tạp.
- Tách ảnh concept thành reference riêng cho từng vật thể.
- Kiểm tra giấy phép model và dependency.
- Chạy Pixal3D single-view.
- Chạy Pixal3D multi-view.
- Chạy TRELLIS.2.
- Chạy TripoSG đối chứng.
- So sánh với kết quả Blender procedural và AI coding hiện tại.
- Đo thời gian, VRAM, chất lượng visual và chi phí cleanup.

**Gate:** Phải có GLB, render nhiều góc và kết quả đánh giá độc lập. Không thông qua chỉ vì ảnh demo đẹp.

## **Phase 1 — Kemo 3D Engine MVP**

Ước tính 1–2 tuần sau khi chọn được model

- Xây model adapter.
- Xây scene specification.
- Xây file versioning.
- Blender render worker.
- Ollama Director.
- Geometry Critic.
- Visual Critic.
- MCP server cơ bản.

**Gate:** Một yêu cầu từ IDE phải tạo được một asset 3D, render kiểm chứng và báo cáo lỗi mà không cần người dùng tự điều khiển Blender trong từng bước.

## **Phase 2 — Closed-loop Optimization**

Ước tính 2–4 tuần

- Landmark và silhouette comparison.
- Multi-view validation.
- Targeted correction.
- Regression guard.
- Automatic rollback.
- Giới hạn số lần thử và GPU budget.
- Lưu toàn bộ dữ liệu thất bại làm tư liệu nghiên cứu.

**Gate:** Chứng minh hệ thống chỉnh sửa có mục tiêu tốt hơn cách yêu cầu AI dựng lại toàn bộ asset.

## **Phase 3 — Game-ready Production**

Ước tính 2–4 tuần

- Retopology.
- UV và texture baking.
- Character skeleton chuẩn.
- Animation compatibility.
- LOD.
- Material library.
- GLB export.
- Godot Compatibility validation.
- Benchmark tại kích thước gameplay thực.

**Gate:** Asset giữ được phong cách sau import và không làm vượt ngân sách frame time, draw calls hay dung lượng tải game đã được đặt ra.

## **Phase 4 — Kemo3D Model Training**

R&D dài hạn, chỉ bắt đầu khi có đủ dữ liệu

- Thu thập ground truth 3D.
- Xây synthetic dataset.
- Fine-tune Director.
- Fine-tune Visual Critic.
- Thử nghiệm fine-tuning 3D backbone.
- Đánh giá trên những asset chưa xuất hiện trong tập huấn luyện.
- So sánh với foundation model gốc.
- Model registry và checkpoint versioning.

**Gate:** Model chuyên dụng phải chứng minh được lợi ích so với backbone gốc trên tập kiểm thử độc lập trước khi thay thế production.

Các mốc trên là ước tính lập kế hoạch, chưa phải cam kết thời gian vì chưa benchmark phần cứng và chất lượng sinh mesh thực tế.
