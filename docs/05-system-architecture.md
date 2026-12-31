# 5. Kiến trúc chi tiết — Kemo 3D Engine

Concept 2D / TurnaroundVision DirectorSegmentation + Depth +CameraStructured Scene GraphAsset RouterProcedural GeometryImage-to-3D ModelCharacter TemplateBlender PipelineMulti-view RenderGeometry & Visual CriticQuality GateTargeted CorrectionsHuman ApprovalGLB + Godot ImportRuntime ValidationChưa đạtĐạt kiểm định

## **5.1. Layer 1 — Visual Intelligence**

Vision model làm nhiệm vụ đọc concept và chuyển nó thành dữ liệu có cấu trúc.

Model ban đầu có thể là Qwen3-VL 8B, có phiên bản trên Ollama hỗ trợ ảnh và tool calling. 

```bash
ollama pull qwen3-vl:8b-instruct
```

Nhưng đầu ra không phải một mô tả văn xuôi kiểu: *"Hãy dựng một nhà thi đấu đẹp mắt"*.

Nó phải xuất ra `SceneSpec` có schema chặt chẽ, ví dụ:

```json
{
  "asset_id": "curtain_back_wall",
  "category": "environment",
  "generation_method": "procedural",
  "material": "matte_fabric",
  "primary_color": "#174D3D",
  "geometry_features": [
    "vertical_soft_folds",
    "hanging_top_edge",
    "visible_bottom_hem"
  ],
  "constraints": {
    "preserve_reference_silhouette": true,
    "editable_mesh": true,
    "game_ready": true
  },
  "unknowns": [
    "actual_fabric_thickness",
    "hidden_back_surface"
  ]
}
```

Các giá trị trong ví dụ chỉ minh họa schema. Hệ thống phải đo lại từ reference thực tế và không được coi phần suy diễn là dữ liệu gốc.

Toàn bộ những skill Just Badminton mà chúng ta đã có trước đây có thể chuyển thành một phần của knowledge base:

- Character Design.
- Stylized Modeling.
- Technical Art.
- Motion.
- Art Direction Review.

Không cần vứt bỏ công sức nghiên cứu trước đây. Chúng ta chuyển các quy tắc ấy thành **ràng buộc, phép kiểm và công cụ thực thi**, thay vì chỉ để chúng tồn tại dưới dạng hướng dẫn viết prompt.

## **5.2. Layer 2 — Phân tích ảnh và khôi phục không gian**

Khi nhận một ảnh concept tổng thể, AI cần thực hiện:

1. Phân vùng từng vật thể bằng mask, không chỉ bounding box.
2. Phân loại vật thể và cây phân cấp của scene.
3. Tạo depth map sơ bộ.
4. Ước lượng vanishing points, phối cảnh và camera.
5. Xác định thứ tự trước/sau, vật thể bị che.
6. Suy ra tỷ lệ không gian dựa trên các kích thước đã biết của sân trong gameplay.
7. Ghi lại độ tin cậy và những phần chưa quan sát được.

Depth Anything 3 là một ứng viên cho depth và camera estimation; SAM 3D Objects là một ứng viên cho phân tích vị trí và tái tạo vật thể. Các kết quả trên concept stylized vẫn phải được kiểm chứng riêng. 

## **5.3. Layer 3 — Asset Router**

Đây là một trong những phần tôi đánh giá quan trọng nhất.

Không phải tất cả vật thể đều nên được dựng bằng cùng một model AI.

[Parametriza BIM – Engenharia de Precisão](https://images.openai.com/static-rsc-4/X3PayqTw0xaQwxBn6EuZB7RYXpbuEifO9UlDnGwJzDer75VD5-PSq_y0ZI9sLZQkeOd67dqf86SpLBzTxEBoCgPIfMvwiQ5rxLIp7ZJzSCfNVdur9c5fw2D4CMOFVKdoI1IHQeaitebBahTbl5PB7ilZKDVexMYvrMet0dzbPlo?purpose=inline)

**Procedural modeling**

- Mặt sân, tường.
- Cửa sắt, khung thép.
- Gạch thông gió.
- Ghế gỗ.

Chính xác, có thể chỉnh kích thước, dễ tái sử dụng.

[Adidas Gym bag with water bottle and towel 3D model | CGTrader](https://images.openai.com/static-rsc-4/5FYNPs-Lz1EsVQbf1GF-zvLX5OC87laSH_MjkvVzIZ-bQMUmFj-dVWJY5hTNKeyrLrSwNUhGDeQ5KMLk-go8nL8fTM_2kFhFjewmBrDRsIwOnmgVU5Ak_zlxu2aBG_x_RuKz3YYZbs0hROctl7jodn7Pwtl7b9BAz7l9cg-SCSs?purpose=inline)

**Image-to-3D**

- Túi thể thao.
- Quạt treo tường.
- Bình nước.
- Vật dụng trang trí.

Dùng Pixal3D hoặc TRELLIS.2 rồi cleanup.

[AI三视图ip打造-aitop100,ai社区](https://images.openai.com/static-rsc-4/lczQPeNTEUpUvXa5VlOlzCkIBsaensMIlj-TRCgAIXSFWfk_X6QdBjtlOR4-SV0CQCJZA71Q1z1BIhu8aJ9S3UJpIJ9kqMb5M37vcm4eX7BkAGGCW8c4jOunnOyKlch7lVJZflvehf5orK8NIKyOriNykc_Otc6SLgM1dyTZ1dc?purpose=inline)

**Character pipeline**

- Mầm, Gió, Sấm.
- Khán giả.
- Tóc, mắt, biểu cảm.
- Skeleton và skinning.

Mesh template kết hợp AI và multi-view.

[Best 7+ Curtain Colors for Your Mustard Walls – DreamyHomeStyle](https://images.openai.com/static-rsc-4/TIoKcFWIRsgdHWg8Yx6pTEues-amiMJPpA4WC4XB1xAbubQQilBX1ThXvTsbU_fWiJkGgvNhXdBeItZI0XlVN0uK8R397c4Km4wDGPJgayx7KeSwQprRZbCFFTrT0IU0DoFQ4oF4laZeOpVyd8QTsgwudF0SiRYczFvz-_hSCpk?purpose=inline)

**Look development**

- Rèm vải.
- Material.
- Ánh sáng.
- Texture và bóng tiếp xúc.

Blender shader, geometry nodes và lighting rig.

Nếu đưa toàn bộ ảnh sân cầu lông vào một model 2D-to-3D và mong rằng nó xuất ra ngay một scene hoàn chỉnh, rất dễ gặp:

- Các vật thể dính liền vào nhau.
- Khán giả dính vào ghế.
- Cửa sắt không có cấu trúc chỉnh sửa được.
- Đường sân bị biến dạng.
- Texture chứa bóng đổ không phù hợp khi đổi góc chiếu sáng.
- Không có collision hoặc skeleton thích hợp.

Đối với game, một scene gồm nhiều asset độc lập có thể chỉnh sửa sẽ giá trị hơn một mesh lớn nhìn đẹp từ duy nhất một góc.
