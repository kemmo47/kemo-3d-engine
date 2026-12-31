# 12. Thử nghiệm đầu tiên tôi muốn thực hiện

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
