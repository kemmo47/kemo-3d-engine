# 10. Yêu cầu phần cứng

Mỗi foundation model có yêu cầu rất khác nhau.

## **VRAM tham chiếu theo tài liệu dự án**

TripoSG

8 GB

Hunyuan3D Shape

10 GB

Hunyuan3D Texture

21 GB

TRELLIS.2

24 GB

Hunyuan3D Full

29 GB

SAM 3D Objects

32 GB

Đây là yêu cầu được các dự án công bố, không phải kết quả benchmark trên cùng phần cứng. Pixal3D cần đo peak VRAM thực tế ở chế độ chuẩn và low-VRAM.

Nếu bạn vẫn sử dụng Mac làm máy phát triển, chúng ta không nhất thiết phải mua GPU ngay.

**Máy phát triển**

Ollama, Blender, MCP, IDE, Godot

**GPU worker**

Linux, NVIDIA CUDA, inference 3D

Chỉ thuê GPU để chạy benchmark hoặc sinh asset khi cần. Sau khi hoàn thành, game của chúng ta chỉ sử dụng asset đã xuất ra. Không cần đưa các AI model hoặc GPU worker vào hạ tầng multiplayer production.

Tôi chưa xác minh cấu hình RAM hoặc GPU trên máy hiện tại của bạn, nên chưa thể chốt model nào chạy local tốt nhất.
