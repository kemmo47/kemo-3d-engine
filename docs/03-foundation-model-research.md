# 3. Research các công nghệ 2D-to-3D hiện có

Điều đáng mừng là chúng ta không nhất thiết phải tự huấn luyện một foundation model 3D từ con số 0. Đặc biệt, trong năm 2026 đã xuất hiện những hướng nghiên cứu rất sát với vấn đề mà chúng ta gặp phải.

## **3.1. Các foundation model đáng thử nghiệm**

[完全ローカルかつCPUで動く日本語対応の軽量TTSモデル「Supertonic 3」、元の写真に忠実な3Dモデルを生成するAIモデル「Pixal3D」など生成AI技術5つを解説（生成AIウィークリー） | テクノエッジ TechnoEdge](https://images.openai.com/static-rsc-4/3wFNfR18u3PB9KEn4vqdXerH-aFiGf9CyWUJYOKprT6RxpZEnLSRax3hTKuEmL29auTSWQYIWjirscxpebAouhE9ZjkdYwO3U3P4rUMN3ifwFziRJvodC-xSxEcRzF3FAuEy1HLMXwstvLHdEPy6q-8XOSDf2Ih9lv6KCqqja_w?purpose=inline)

**Pixal3D**

Ưu tiên P0

Tencent ARC Lab · SIGGRAPH 2026

Sử dụng back-projection để liên kết đặc trưng pixel 2D trực tiếp với không gian 3D. Đây là hướng rất đáng thử cho yêu cầu bám sát concept gốc của chúng ta.

Hỗ trợ single-view, multi-view, mesh GLB, vật liệu PBR. Có mã huấn luyện và trọng số MIT, cần kiểm tra thêm giấy phép các dependency.

[GitHub](https://github.com/TencentARC/Pixal3D?utm_source=chatgpt.com) · [Hugging Face](https://huggingface.co/TencentARC/Pixal3D?utm_source=chatgpt.com)


[よりリアルになった画像 to 3Dモデル「TRELLIS.2」Microsoftが発表、動画をPOVに変換するAI「EgoX」など生成AI技術5つを解説（生成AIウィークリー） | テクノエッジ TechnoEdge](https://images.openai.com/static-rsc-4/PgE_EkNb-heBbRkWaQKkThV0fmx1wiPYbSnVgAeB8CnKSrPLu7dzYjlsUTHCKPMnyrwJBhg_HPMRPzdBpNKCM_SdJORfHvotah8E4gRNUK7gMo2b2nPVgbsD10BGGwaW4qtCW2NlPKHdCCIDJpKUfOhJOCX1ut1HWq5z6yS-xrA?purpose=inline)

**TRELLIS.2**

Ưu tiên P0

Microsoft · 4B parameters

Foundation model sinh hình học 3D và vật liệu. Có khả năng biểu diễn hình khối phức tạp, bề mặt mở, chi tiết sắc và độ trong suốt.

Yêu cầu NVIDIA GPU từ 24 GB VRAM theo repository chính thức. Trọng số và repository công bố MIT.

[GitHub](https://github.com/microsoft/TRELLIS.2?utm_source=chatgpt.com) · [Hugging Face](https://huggingface.co/microsoft/TRELLIS.2-4B?utm_source=chatgpt.com)


[Meta releases AI 'SAM 3D Body' and 'SAM 3D Objects' that can cut out only the desired person or object from a single photo and create a 3D model - GIGAZINE](https://images.openai.com/static-rsc-4/-y44y8pLON4pUiOqGPqfycXHbSnVsWRD_PpP9Su-tdZWkkZq7bfTKjYWgo6YwWGHMYoIjL-zQ5A4Loi8z6sde5frM9tleORBOWDkYhNOf-v23bFBVaoTaO_Tqv27ZNEswFN6pIec9jaN0CQLEjNUmfIqP8ouYPKpAilnST0xWvc?purpose=inline)

**SAM 3D Objects**

Ưu tiên P1

Meta AI

Đặc biệt hữu ích khi ảnh đầu vào là một cảnh có nhiều đối tượng. Có khả năng tái tạo riêng từng vật thể dựa trên mask và ước lượng vị trí trong không gian.

Môi trường chính thức yêu cầu NVIDIA GPU từ 32 GB VRAM. Các vấn đề tiếp xúc vật thể và giao xuyên vẫn cần xử lý bên ngoài.

[GitHub](https://github.com/facebookresearch/sam-3d-objects?utm_source=chatgpt.com) · [Trang nghiên cứu](https://ai.meta.com/sam3d/?utm_source=chatgpt.com)


[Yangguang Li (@ygLi212175) on X](https://images.openai.com/static-rsc-4/-sYiOcakxeyoEmaMj7ck9t-N8PrUydP4Xrr6ztZXfmEulzg0k3A6cQNPPRxB8RIWsPt0-OBb-t0yM2N5wwpeSQL6-u0TSmqsRnEhAMGshqx7C-PWb-OoEaf6DB90N3j3CLpOaNGwtOACUQskUisGA8F3Urez7kHm-MuydcYof0c?purpose=inline)

**TripoSG**

Baseline nhẹ

VAST AI · 1.5B parameters

Tập trung vào tạo hình học 3D từ ảnh. Phù hợp làm đối chứng về chất lượng geometry với chi phí phần cứng thấp hơn.

Khoảng 8 GB VRAM trở lên. Model MIT, nhưng phải thay bộ tách nền RMBG-1.4 không dành cho thương mại trong demo nếu sử dụng thương mại.

[GitHub](https://github.com/VAST-AI-Research/TripoSG?utm_source=chatgpt.com) · [Hugging Face](https://huggingface.co/VAST-AI/TripoSG?utm_source=chatgpt.com)


[Hunyuan3D-2.1: From images to high-fidelity 3D with PBR materials | Product Hunt](https://images.openai.com/static-rsc-4/aMHGlVu9nAukhJO02Fp78Kh7hYyEFQYQpdHLzqH-VOs5L887JMs3XUfunTRJma6owk6UBCBzk8AANXVjMxfu41-qseaTdZevfZp036d503XorUbjlPmIyoE8WComGFCQCjGWJu6ShAx4pkIXhdCYwyhoc_g0Iy5wWFBSAMGgk0Y?purpose=inline)

**Hunyuan3D 2.1**

Kiểm tra giấy phép

Tencent

Tách riêng sinh geometry và texture. Công bố yêu cầu 10 GB VRAM cho shape, 21 GB cho texture và 29 GB cho cả hai.

Đáng nghiên cứu về kỹ thuật nhưng giấy phép có giới hạn lãnh thổ, kể cả đối với output. Không chọn làm backend sản xuất mặc định khi Just Badminton dự kiến phát hành Steam toàn cầu.

[GitHub](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1?utm_source=chatgpt.com)


## **3.2. Phát hiện quan trọng nhất: Pixal3D**

Đây là model khiến tôi muốn xem xét lại chiến lược 2D-to-3D trước đây của chúng ta.

Những model generative 3D thông thường có thể tạo ra một vật thể hợp lý về mặt ngữ nghĩa, nhưng lại thay đổi tỷ lệ, silhouette hoặc vị trí các chi tiết quan trọng.

Pixal3D tập trung giải quyết sự không tương ứng giữa pixel 2D và hình học 3D.

Minh họa nguyên lý liên kết đặc trưng hình ảnh với không gian 3D, không phải output thử nghiệm thực tế.

Những điểm đặc biệt đáng quan tâm:

- Tháng 5/2026: phát hành inference, mã huấn luyện và công cụ chuẩn bị dữ liệu.
- Có phiên bản cải tiến dựa trên TRELLIS.2.
- Tháng 9/2026: bổ sung inference từ nhiều góc nhìn.
- Hỗ trợ GLB và chế độ giảm mức sử dụng VRAM. 

  [image](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)

**Tại sao phù hợp với Just Badminton?**

Chúng ta đã có concept và từng tạo bảng turnaround cho các nhân vật. Thay vì ép AI đoán toàn bộ hình khối từ một hình chính diện, có thể cung cấp nhiều góc đã được duyệt làm điều kiện đầu vào.

Tuy nhiên, tôi chưa khẳng định Pixal3D sẽ cho kết quả tốt nhất trên nhân vật Mầm hay sân cầu lông. Điều đó cần được chứng minh bằng benchmark thực tế, không dựa vào demo đẹp của nhà phát triển.
