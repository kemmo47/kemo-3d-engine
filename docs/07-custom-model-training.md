# 7. Xây dựng model riêng của Kemo Studio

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

Pixal3D đặc biệt đáng xem xét ở giai đoạn này vì repository đã cung cấp quy trình huấn luyện riêng các thành phần cấu trúc không gian, shape và texture. 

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
