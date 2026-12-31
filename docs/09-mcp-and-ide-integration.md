# 9. Tích hợp với Ollama, Codex, Claude và Antigravity

Chúng ta không cần xây lại một IDE AI mới.

Xây Kemo 3D Engine thành một service có REST API và MCP server để các IDE gọi được các chức năng chuyên biệt.

CodexKemo MCPClaudeAntigravityIDE khácKemo 3D APIOllama DirectorGPU 3D WorkersBlender WorkerValidation Engine

Blender MCP hiện có đã chứng minh hướng tích hợp AI với Blender là khả thi, bao gồm việc chạy Python, kiểm tra scene và xem các góc render. Tuy nhiên, MCP chỉ là lớp giao tiếp công cụ, không tự bổ sung năng lực sinh hình học hoặc khả năng thẩm mỹ cho AI. 


ahujasid/mcp-for-blender at blog.yuv.ai · GitHub



### **Các MCP tool chúng ta sẽ xây dựng**

| Tool                   | Trách nhiệm               |
| ---------------------- | ------------------------- |
| `analyze_reference`    | Đọc và phân tích hình ảnh |
| `segment_scene`        | Tách vật thể              |
| `create_asset_spec`    | Tạo thông số dựng hình    |
| `generate_mesh`        | Gọi foundation model 3D   |
| `construct_procedural` | Dựng asset có quy tắc     |
| `render_multiview`     | Render nhiều góc          |
| `compare_reference`    | Đo sai lệch               |
| `refine_asset`         | Chỉnh sửa vùng lỗi        |
| `validate_mesh`        | Kiểm tra mesh             |
| `export_godot_asset`   | Xuất GLB                  |
| `verify_runtime`       | Xác minh trong Godot      |
| `rollback_asset`       | Khôi phục phiên bản trước |

Có thể giới hạn các thao tác chỉnh sửa qua schema và worker riêng. AI không được tự ý ghi đè asset đã duyệt, chạy script không kiểm soát hay thay đổi toàn bộ project game.

## **Stack kỹ thuật đề xuất**

| Thành phần          | Công nghệ                 |
| ------------------- | ------------------------- |
| Director            | Ollama + Vision LLM       |
| Backend API         | Python FastAPI            |
| AI inference        | PyTorch / CUDA            |
| 3D foundation       | Pixal3D, TRELLIS.2        |
| 3D editor           | Blender Python API        |
| Workflow thử nghiệm | ComfyUI hoặc Python CLI   |
| Geometry analysis   | Trimesh, Open3D           |
| Image analysis      | OpenCV, PyTorch           |
| Storage ban đầu     | Local filesystem + SQLite |
| IDE integration     | MCP                       |
| Engine đích         | Godot 4                   |
| Asset interchange   | glTF 2.0 / GLB            |

Godot khuyến nghị glTF 2.0 cho việc import scene 3D, đồng thời hỗ trợ định dạng `.glb`. 


Godot Engine (stable) documentation in English



### **Cấu trúc project**

```plaintext
kemo-3d-engine/
├── director/
├── model-adapters/
│   ├── pixal3d/
│   ├── trellis2/
│   ├── triposg/
│   └── sam3d/
├── perception/
├── scene-graph/
├── blender-workers/
├── evaluators/
│   ├── geometry/
│   ├── visual/
│   └── runtime/
├── procedural/
├── character-rigs/
├── art-profiles/
│   └── just-badminton/
├── training/
├── benchmarks/
├── mcp-server/
├── api/
└── artifacts/
```

Tôi sẽ chọn kiến trúc modular monolith kết hợp worker độc lập ở phiên bản đầu. Chưa cần Kubernetes, Redis hay một hệ thống microservices phức tạp cho công cụ R&D nội bộ.
