# **Nghiên cứu xây dựng AI chuyên dụng 2D-to-3D — Kemo Studio**

## **1. Nhìn nhận lại bản chất vấn đề**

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

## **2. Phân tích ba hình ảnh bạn cung cấp**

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

# **3. Research các công nghệ 2D-to-3D hiện có**

Điều đáng mừng là chúng ta không nhất thiết phải tự huấn luyện một foundation model 3D từ con số 0. Đặc biệt, trong năm 2026 đã xuất hiện những hướng nghiên cứu rất sát với vấn đề mà chúng ta gặp phải.

## **3.1. Các foundation model đáng thử nghiệm**

[完全ローカルかつCPUで動く日本語対応の軽量TTSモデル「Supertonic 3」、元の写真に忠実な3Dモデルを生成するAIモデル「Pixal3D」など生成AI技術5つを解説（生成AIウィークリー） | テクノエッジ TechnoEdge](https://images.openai.com/static-rsc-4/3wFNfR18u3PB9KEn4vqdXerH-aFiGf9CyWUJYOKprT6RxpZEnLSRax3hTKuEmL29auTSWQYIWjirscxpebAouhE9ZjkdYwO3U3P4rUMN3ifwFziRJvodC-xSxEcRzF3FAuEy1HLMXwstvLHdEPy6q-8XOSDf2Ih9lv6KCqqja_w?purpose=inline)

**Pixal3D**

Ưu tiên P0

Tencent ARC Lab · SIGGRAPH 2026

Sử dụng back-projection để liên kết đặc trưng pixel 2D trực tiếp với không gian 3D. Đây là hướng rất đáng thử cho yêu cầu bám sát concept gốc của chúng ta.

Hỗ trợ single-view, multi-view, mesh GLB, vật liệu PBR. Có mã huấn luyện và trọng số MIT, cần kiểm tra thêm giấy phép các dependency.

[GitHub](https://github.com/TencentARC/Pixal3D?utm_source=chatgpt.com) · [Hugging Face](https://huggingface.co/TencentARC/Pixal3D?utm_source=chatgpt.com)

Nguồn:&#x20;

GitHub+2

[よりリアルになった画像 to 3Dモデル「TRELLIS.2」Microsoftが発表、動画をPOVに変換するAI「EgoX」など生成AI技術5つを解説（生成AIウィークリー） | テクノエッジ TechnoEdge](https://images.openai.com/static-rsc-4/PgE_EkNb-heBbRkWaQKkThV0fmx1wiPYbSnVgAeB8CnKSrPLu7dzYjlsUTHCKPMnyrwJBhg_HPMRPzdBpNKCM_SdJORfHvotah8E4gRNUK7gMo2b2nPVgbsD10BGGwaW4qtCW2NlPKHdCCIDJpKUfOhJOCX1ut1HWq5z6yS-xrA?purpose=inline)

**TRELLIS.2**

Ưu tiên P0

Microsoft · 4B parameters

Foundation model sinh hình học 3D và vật liệu. Có khả năng biểu diễn hình khối phức tạp, bề mặt mở, chi tiết sắc và độ trong suốt.

Yêu cầu NVIDIA GPU từ 24 GB VRAM theo repository chính thức. Trọng số và repository công bố MIT.

[GitHub](https://github.com/microsoft/TRELLIS.2?utm_source=chatgpt.com) · [Hugging Face](https://huggingface.co/microsoft/TRELLIS.2-4B?utm_source=chatgpt.com)

Nguồn:&#x20;

GitHub+1

[Meta releases AI 'SAM 3D Body' and 'SAM 3D Objects' that can cut out only the desired person or object from a single photo and create a 3D model - GIGAZINE](https://images.openai.com/static-rsc-4/-y44y8pLON4pUiOqGPqfycXHbSnVsWRD_PpP9Su-tdZWkkZq7bfTKjYWgo6YwWGHMYoIjL-zQ5A4Loi8z6sde5frM9tleORBOWDkYhNOf-v23bFBVaoTaO_Tqv27ZNEswFN6pIec9jaN0CQLEjNUmfIqP8ouYPKpAilnST0xWvc?purpose=inline)

**SAM 3D Objects**

Ưu tiên P1

Meta AI

Đặc biệt hữu ích khi ảnh đầu vào là một cảnh có nhiều đối tượng. Có khả năng tái tạo riêng từng vật thể dựa trên mask và ước lượng vị trí trong không gian.

Môi trường chính thức yêu cầu NVIDIA GPU từ 32 GB VRAM. Các vấn đề tiếp xúc vật thể và giao xuyên vẫn cần xử lý bên ngoài.

[GitHub](https://github.com/facebookresearch/sam-3d-objects?utm_source=chatgpt.com) · [Trang nghiên cứu](https://ai.meta.com/sam3d/?utm_source=chatgpt.com)

Nguồn:&#x20;

ai.meta.com+1

[Yangguang Li (@ygLi212175) on X](https://images.openai.com/static-rsc-4/-sYiOcakxeyoEmaMj7ck9t-N8PrUydP4Xrr6ztZXfmEulzg0k3A6cQNPPRxB8RIWsPt0-OBb-t0yM2N5wwpeSQL6-u0TSmqsRnEhAMGshqx7C-PWb-OoEaf6DB90N3j3CLpOaNGwtOACUQskUisGA8F3Urez7kHm-MuydcYof0c?purpose=inline)

**TripoSG**

Baseline nhẹ

VAST AI · 1.5B parameters

Tập trung vào tạo hình học 3D từ ảnh. Phù hợp làm đối chứng về chất lượng geometry với chi phí phần cứng thấp hơn.

Khoảng 8 GB VRAM trở lên. Model MIT, nhưng phải thay bộ tách nền RMBG-1.4 không dành cho thương mại trong demo nếu sử dụng thương mại.

[GitHub](https://github.com/VAST-AI-Research/TripoSG?utm_source=chatgpt.com) · [Hugging Face](https://huggingface.co/VAST-AI/TripoSG?utm_source=chatgpt.com)

Nguồn:&#x20;

GitHub+1

[Hunyuan3D-2.1: From images to high-fidelity 3D with PBR materials | Product Hunt](https://images.openai.com/static-rsc-4/aMHGlVu9nAukhJO02Fp78Kh7hYyEFQYQpdHLzqH-VOs5L887JMs3XUfunTRJma6owk6UBCBzk8AANXVjMxfu41-qseaTdZevfZp036d503XorUbjlPmIyoE8WComGFCQCjGWJu6ShAx4pkIXhdCYwyhoc_g0Iy5wWFBSAMGgk0Y?purpose=inline)

**Hunyuan3D 2.1**

Kiểm tra giấy phép

Tencent

Tách riêng sinh geometry và texture. Công bố yêu cầu 10 GB VRAM cho shape, 21 GB cho texture và 29 GB cho cả hai.

Đáng nghiên cứu về kỹ thuật nhưng giấy phép có giới hạn lãnh thổ, kể cả đối với output. Không chọn làm backend sản xuất mặc định khi Just Badminton dự kiến phát hành Steam toàn cầu.

[GitHub](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1?utm_source=chatgpt.com)

Nguồn:&#x20;

GitHub+1

## **3.2. Phát hiện quan trọng nhất: Pixal3D**

Đây là model khiến tôi muốn xem xét lại chiến lược 2D-to-3D trước đây của chúng ta.

Những model generative 3D thông thường có thể tạo ra một vật thể hợp lý về mặt ngữ nghĩa, nhưng lại thay đổi tỷ lệ, silhouette hoặc vị trí các chi tiết quan trọng.

Pixal3D tập trung giải quyết sự không tương ứng giữa pixel 2D và hình học 3D.

Minh họa nguyên lý liên kết đặc trưng hình ảnh với không gian 3D, không phải output thử nghiệm thực tế.

Những điểm đặc biệt đáng quan tâm:

- Tháng 5/2026: phát hành inference, mã huấn luyện và công cụ chuẩn bị dữ liệu.
- Có phiên bản cải tiến dựa trên TRELLIS.2.
- Tháng 9/2026: bổ sung inference từ nhiều góc nhìn.
- Hỗ trợ GLB và chế độ giảm mức sử dụng VRAM.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

  GitHub+2



**Tại sao phù hợp với Just Badminton?**

Chúng ta đã có concept và từng tạo bảng turnaround cho các nhân vật. Thay vì ép AI đoán toàn bộ hình khối từ một hình chính diện, có thể cung cấp nhiều góc đã được duyệt làm điều kiện đầu vào.

Tuy nhiên, tôi chưa khẳng định Pixal3D sẽ cho kết quả tốt nhất trên nhân vật Mầm hay sân cầu lông. Điều đó cần được chứng minh bằng benchmark thực tế, không dựa vào demo đẹp của nhà phát triển.

# **4. Có nên tạo hẳn một AI model riêng chạy trên Ollama?**

**Có, nhưng không nên giới hạn toàn bộ hệ thống trong Ollama.**

Ollama hỗ trợ các vision-language model có khả năng nhận ảnh, phân tích và xuất dữ liệu theo JSON schema.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.ollama.com\&sz=32)

Ollama+1



Tuy nhiên, các model sinh mesh 3D đang nghiên cứu sử dụng kiến trúc và runtime chuyên dụng, chẳng hạn PyTorch, CUDA, flow-matching transformer và 3D VAE. Không thể đơn giản chuyển chúng thành GGUF rồi chạy như một LLM trên Ollama.

Tôi đề xuất chia hệ thống riêng của chúng ta thành ba phần.

**Kemo 3D Director**

Vision LLM chạy trên Ollama.

Phân tích ảnh, hiểu art direction, lập kế hoạch dựng hình và điều phối.

**Kemo 3D Generator**

Pixal3D / TRELLIS.2 / SAM 3D / Blender.

Trực tiếp sinh hình học, vật liệu và cấu trúc scene.

**Kemo 3D Critic**

Hệ thống kiểm định bằng hình ảnh và hình học.

Render, đối chiếu, phát hiện sai lệch và yêu cầu chỉnh sửa.

**Game-ready Asset**

Blender · GLB · Godot · Báo cáo nghiệm thu

Đây là sự khác biệt giữa việc tạo một chatbot biết nói về 3D và một hệ thống AI thực sự có khả năng sản xuất 3D.

## **4.1. So sánh các chiến lược phát triển**

| Giải pháp                                           | Chi phí R&D | Khả năng kiểm soát          | Đề xuất                 |
| --------------------------------------------------- | ----------- | --------------------------- | ----------------------- |
| Custom prompt + Ollama Modelfile                    | Thấp        | Thấp đối với geometry       | Chỉ dùng làm thử nghiệm |
| Fine-tune một Coding LLM                            | Trung bình  | Chủ yếu cải thiện lập trình | Chưa ưu tiên            |
| Foundation model 3D + Blender + Critic              | Trung bình  | Cao hơn                     | **Ưu tiên**             |
| Fine-tune foundation model 3D theo phong cách riêng | Cao         | Có tiềm năng rất cao        | Giai đoạn sau           |
| Huấn luyện foundation model 3D từ đầu               | Rất cao     | Cao về lý thuyết            | Không phù hợp hiện tại  |

Mục tiêu dài hạn của chúng ta là có model riêng, nhưng bước đầu cần xây được hệ thống sinh dữ liệu và đo lường đáng tin cậy. Nếu không, việc fine-tune có nguy cơ chỉ làm cho model học lại những lỗi tạo hình đã có.

# **5. Kiến trúc chi tiết — Kemo 3D Engine**

Concept 2D / TurnaroundVision DirectorSegmentation + Depth +CameraStructured Scene GraphAsset RouterProcedural GeometryImage-to-3D ModelCharacter TemplateBlender PipelineMulti-view RenderGeometry & Visual CriticQuality GateTargeted CorrectionsHuman ApprovalGLB + Godot ImportRuntime ValidationChưa đạtĐạt kiểm định

## **5.1. Layer 1 — Visual Intelligence**

Vision model làm nhiệm vụ đọc concept và chuyển nó thành dữ liệu có cấu trúc.

Model ban đầu có thể là Qwen3-VL 8B, có phiên bản trên Ollama hỗ trợ ảnh và tool calling.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ollama.com\&sz=32)

ollama.com+1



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

Depth Anything 3 là một ứng viên cho depth và camera estimation; SAM 3D Objects là một ứng viên cho phân tích vị trí và tái tạo vật thể. Các kết quả trên concept stylized vẫn phải được kiểm chứng riêng.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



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

# **6. Cơ chế quan trọng nhất: AI có thể tự nhìn và sửa sản phẩm**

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

Có thể nghiên cứu thêm differentiable rendering bằng các công cụ như nvdiffrast để biến sai lệch khi render thành tín hiệu tối ưu hóa hình học, thay vì yêu cầu LLM sửa Blender script bằng phỏng đoán.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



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

# **7. Xây dựng model riêng của Kemo Studio**

Đây mới là hướng R&D lâu dài mà tôi thực sự muốn chúng ta theo đuổi.

## **Giai đoạn 1 — Custom Specialist**

Tạo `kemo-3d-director` dựa trên một vision model hiện có.

- System prompt chuyên môn hóa.
- Bộ kiến thức mỹ thuật 3D.
- Bộ công cụ Blender chuyên dụng.
- Bộ quy chuẩn Just Badminton.
- Structured output.
- Retrieval từ asset và các bản thiết kế đã duyệt.

Ở giai đoạn này, chúng ta chưa thay đổi trọng số model.

## **Giai đoạn 2 — Fine-tune Director và Critic**

Thu thập dữ liệu từ quá trình sản xuất thực tế:

| Dữ liệu đầu vào     | Dữ liệu học tương ứng               |
| ------------------- | ----------------------------------- |
| Concept 2D          | Phân loại asset và phương pháp dựng |
| Render 3D bị lỗi    | Vùng lỗi, nguyên nhân, cách sửa     |
| Render trước và sau | Thay đổi nào tạo cải thiện          |
| Blender scene       | Cấu trúc mesh, vật liệu, thông số   |
| Hai phiên bản asset | Bản nào được người dùng ưu tiên     |
| Import Godot bị lỗi | Nguyên nhân kỹ thuật và bản sửa     |

Có thể thử nghiệm supervised fine-tuning, LoRA/QLoRA đối với backbone vision-language phù hợp.

Điều quan trọng là chúng ta huấn luyện AI **nhận biết và khắc phục các lỗi tạo hình thực tế**, không chỉ huấn luyện thêm kiến thức lý thuyết về Blender.

## **Giai đoạn 3 — Fine-tune 3D Generator**

Khi đã có đủ dữ liệu chất lượng, mới tiến hành chuyên môn hóa foundation model 3D.

Dataset sản xuất nội bộ

[44 Simple Drawing Concepts for Girls: Sketching Women for Beginners - Rizal Hadizan | キャラクタースケッチ, キャラクターデザイン, 3d アートワーク](https://images.openai.com/static-rsc-4/liR_mvwZn2qE-4SYGaPadA9JgVGsjWOBIQr39QPC4HJHzzXOXDporyqQdv0WgSKjWw5InC66j4Tv5aJe-86Zqhl0XK_UPAzX2Eeh8nfVjy3SZzM9_CIsoTaeLQ7WIII-oXaf7NwgbnVfMjP_TR-Uw8Mgqvvj1lIhGqAMaZl-ShU?purpose=inline)

Concept

[Diseño y Modelado de Personajes 3D para animación – Blender Perú – Cursos de Diseño y Animación 3D](https://images.openai.com/static-rsc-4/DBjbSehPsV-KdgNKB4JYr1n0qSJZOqC9LruiFMZ0r2MyPY9XGpPww4Nu_cXW7XZzm-qZP35jfcCXucb0c8ZU4AVPO2BwCsxWpgScFEnaQ0lebeiwcm5FO57Bz4WX7ycRwtLBlNad7p0hm1MAut-NNKbXlIP1ZOh4ocABGJmFutk?purpose=inline)

Ground truth mesh

[See in Action | Narrative Coders](https://images.openai.com/static-rsc-4/DLRiAE5k398pikjii5nkktrX3sIQyp6AQVKYuDAh3ZXQH9lCFZitD-RkXPIhWO8dgE4bOQnpeKPYBCIwoRB_qD7hC_a9q4tuUmbDoWRHX07tI5HPWh49Bu10k7ndvMJ2-syv98Url5su_jkQoRd1IDDK82iq1TRTvs4MoJkQ-p4?purpose=inline)

Multi-view render

**3D training pipeline**

Shape · Geometry · PBR Materials

### **Kemo3D-Stylized-v1**

Model chuyên môn hóa dự kiến

Pixal3D đặc biệt đáng xem xét ở giai đoạn này vì repository đã cung cấp quy trình huấn luyện riêng các thành phần cấu trúc không gian, shape và texture.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



### **Dataset phải học phong cách gì?**

Tôi không muốn model của chúng ta tạo ra tất cả mọi thể loại 3D.

Trước mắt chỉ tập trung vào:

- Stylized cartoon.
- Chibi characters.
- 3D environment dành cho game.
- Vật thể đời thường.
- Kiến trúc và không gian Việt Nam.
- Vật liệu matte, màu sắc có kiểm soát.
- Topology phục vụ realtime rendering.

Đây là lĩnh vực đủ hẹp để chúng ta có thể xây dựng phong cách riêng, thay vì cạnh tranh trực tiếp với những foundation model hàng tỷ tham số của Microsoft, Tencent hay Meta.

### **Lưu ý về dữ liệu huấn luyện**

Từ một model 3D đã được duyệt, có thể tự động tạo hàng chục ảnh render ở nhiều góc camera, điều kiện chiếu sáng và khoảng cách khác nhau.

Ví dụ:

- 100 asset 3D nội bộ.
- 24 góc nhìn cho mỗi asset.
- 3 điều kiện ánh sáng.

Ta có 7.200 ảnh render phục vụ nghiên cứu. Tuy nhiên, đây vẫn chỉ là **100 hình học độc lập**, không phải 7.200 asset khác nhau.

Phải chia tập train/validation/test theo asset gốc để tránh data leakage. Đồng thời, chỉ sử dụng dữ liệu có quyền huấn luyện và quyền khai thác phù hợp.

# **8. Phương án riêng cho sân cầu lông Just Badminton**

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

# **9. Tích hợp với Ollama, Codex, Claude và Antigravity**

Chúng ta không cần xây lại một IDE AI mới.

Xây Kemo 3D Engine thành một service có REST API và MCP server để các IDE gọi được các chức năng chuyên biệt.

CodexKemo MCPClaudeAntigravityIDE khácKemo 3D APIOllama DirectorGPU 3D WorkersBlender WorkerValidation Engine

Blender MCP hiện có đã chứng minh hướng tích hợp AI với Blender là khả thi, bao gồm việc chạy Python, kiểm tra scene và xem các góc render. Tuy nhiên, MCP chỉ là lớp giao tiếp công cụ, không tự bổ sung năng lực sinh hình học hoặc khả năng thẩm mỹ cho AI.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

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

Godot khuyến nghị glTF 2.0 cho việc import scene 3D, đồng thời hỗ trợ định dạng `.glb`.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.godotengine.org\&sz=32)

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

# **10. Yêu cầu phần cứng**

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

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+3

Nếu bạn vẫn sử dụng Mac làm máy phát triển, chúng ta không nhất thiết phải mua GPU ngay.

**Máy phát triển**

Ollama, Blender, MCP, IDE, Godot

**GPU worker**

Linux, NVIDIA CUDA, inference 3D

Chỉ thuê GPU để chạy benchmark hoặc sinh asset khi cần. Sau khi hoàn thành, game của chúng ta chỉ sử dụng asset đã xuất ra. Không cần đưa các AI model hoặc GPU worker vào hạ tầng multiplayer production.

Tôi chưa xác minh cấu hình RAM hoặc GPU trên máy hiện tại của bạn, nên chưa thể chốt model nào chạy local tốt nhất.

# **11. Roadmap nghiên cứu và phát triển**

Tôi không muốn chúng ta lại rơi vào vòng lặp của dự án Mầm trước đây: dựng rất nhiều phiên bản nhưng không có tiêu chí xác định khi nào phương pháp đang đi sai hướng.

## **Phase 0 — Research & Benchmark**



Bắt đầu tại đây

&#x20;Ước tính 3–5 ngày R&D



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

# **12. Thử nghiệm đầu tiên tôi muốn thực hiện**

Thay vì bắt đầu ngay với nhân vật Mầm hoặc toàn bộ sân, tôi muốn chọn bốn asset đại diện sau:

[Gym Bag, Sports and Fitness Gym equipment, 3D rendering.](https://images.openai.com/static-rsc-4/wbweb_e3eTe2H85I6zeYfuQaUEPBJ2L8LLhOXEGTLxTMaod_1Yb1br8R8_0guoCfcBUQ998o4I7iFdtG6Uv0zNlhEUmASls-EiJoW7wBb33q4FTAMftPlUmpZrtOkAPcwjTfnLruSaCCjxHn0MMzbLoM02qP15diLIx-SLENUgOkmWrW-JiHngQBjDnQCTdQ?purpose=inline)

**Case A — Túi thể thao**

Kiểm hình học hữu cơ vừa phải, texture, quai xách.

[Wall Fan 3D Model - A23D](https://images.openai.com/static-rsc-4/0cxXwinuHz5Bj_UuVxrvhpUybQdqZBjwE5UluU-JYD4ys-EFZ30nGoGNlNB-9sGcHUNm7UUzK8_dp3lml-Uho2imHIOylu5Uxm7bHbZ_Avfk6DVQGMZ6_o6CIl_GwnaXfr2e-7epFM15Sm8BQxHi9rHmF3uknQZoUUD3EvssCEw?purpose=inline)

**Case B — Quạt treo tường**

Kiểm chi tiết mỏng, hình rỗng và cấu trúc.

[3D model Curtain Game-Ready VR / AR / low-poly | CGTrader](https://images.openai.com/static-rsc-4/VobStB1EC0dbDSlSVJDq9ScF24loqkq9baL6-fMW_kmS0R3fuloGGShLfQxRHtH4JSlBxejUSqME3HBSWThHVixo43vq1MmFfp6Aor_oYq85l3s623G11gVJ4It6UPV_bUl5LCzCSnchmaaEK1_Rcc1EHfOjuKRiufCvP-9x8uU?purpose=inline)

**Case C — Rèm cuối sân**

Kiểm procedural modeling và vật liệu.

[Cute 3D Cartoon Kid with Blurred Realistic Background | SplitShire](https://images.openai.com/static-rsc-4/v1uEPuMa7-wdkKO-3uGlTkfo0WJ9efsVp42_rfw1tbdXGM8cCYhwBcWzPmSMtlK1gzgle6xrakFQ3JNZWpU8_SM-ca4iqGC8zMs4uMlplpbQ8l8zWvdeOWySW8p7aRFndML61sT5o7p_R35sEgxOi5OChyduJx5NzW46XcVNBS0?purpose=inline)

**Case D — Nhân vật Mầm**

Kiểm identity, tỷ lệ, silhouette và multi-view.

Với mỗi asset, chuẩn bị cùng một ảnh đầu vào, cùng camera kiểm tra và cùng quy chuẩn nghiệm thu.

| Candidate | Phương pháp                            |
| --------- | -------------------------------------- |
| A         | AI Coding Agent + Blender hiện tại     |
| B         | TripoSG                                |
| C         | TRELLIS.2                              |
| D         | Pixal3D single-view                    |
| E         | Pixal3D multi-view, khi có đủ ảnh      |
| F         | Hybrid 3D Generator + Blender + Critic |

Chạy từ 3 seed cho mỗi phương pháp sinh ngẫu nhiên. Không tự ý thay đổi seed hàng chục lần để chỉ lựa ra trường hợp đẹp nhất rồi tuyên bố model đạt yêu cầu.

### **Chỉ tiêu thành công của PoC**

- Asset có thể mở trong Blender.
- Fidelity tốt hơn baseline trên nhiều góc nhìn.
- Thời gian chỉnh sửa thủ công giảm đáng kể.
- Không xuất hiện lỗi mới ở vùng đã đạt.
- Có khả năng export và sử dụng trong Godot.
- Người dùng duyệt trực tiếp chất lượng hình ảnh.

Nếu mô hình AI sinh 3D không vượt được procedural modeling ở một loại asset, chúng ta sẽ giữ procedural cho loại đó. Không cố dùng AI tạo mesh bằng mọi giá.

# **13. Kết luận và đề xuất chốt hướng R&D**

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