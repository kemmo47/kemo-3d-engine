# Kemo 3D Engine — Research documentation

**Trạng thái:** Research / Architecture proposal — chưa chạy inference, chưa benchmark, chưa huấn luyện model.

Mục tiêu: hệ thống AI 2D-to-3D chuyên dụng cho stylized game assets, tích hợp Ollama, Blender, Godot và IDE qua MCP.

## Mục lục

1. [Nhìn nhận lại bản chất vấn đề](01-problem-analysis.md)
2. [Phân tích ba hình ảnh bạn cung cấp](02-visual-reference-analysis.md)
3. [Research các công nghệ 2D-to-3D hiện có](03-foundation-model-research.md)
4. [Có nên tạo hẳn một AI model riêng chạy trên Ollama?](04-ollama-and-model-strategy.md)
5. [Kiến trúc chi tiết — Kemo 3D Engine](05-system-architecture.md)
6. [Cơ chế quan trọng nhất: AI có thể tự nhìn và sửa sản phẩm](06-closed-loop-quality-validation.md)
7. [Xây dựng model riêng của Kemo Studio](07-custom-model-training.md)
8. [Phương án riêng cho sân cầu lông Just Badminton](08-just-badminton-case-study.md)
9. [Tích hợp với Ollama, Codex, Claude và Antigravity](09-mcp-and-ide-integration.md)
10. [Yêu cầu phần cứng](10-hardware-requirements.md)
11. [Roadmap nghiên cứu và phát triển](11-development-roadmap.md)
12. [Thử nghiệm đầu tiên tôi muốn thực hiện](12-poc-benchmark-plan.md)
13. [Kết luận và đề xuất chốt hướng R&D](13-research-conclusion.md)

## Hướng dẫn bàn giao

- Đọc 01–05 để hiểu vấn đề và kiến trúc.
- Đọc 06 để nắm quality gates và regression guard.
- Bắt đầu triển khai từ 11 và 12, Phase 0; không fine-tune trước khi có benchmark.
- Các ngưỡng, thời gian, yêu cầu VRAM và thông tin giấy phép là nội dung khảo sát, cần xác minh trước khi sử dụng.
- Hình minh họa là liên kết ngoài, không phải asset gốc hoặc output đã kiểm thử.
- Bảo toàn gameplay và asset đã duyệt; không tự ý ghi đè.

## Nguồn

Tài liệu nghiên cứu do người dùng cung cấp ngày 31/12/2026. Bản gốc được lưu tại `source/original-research.md`. Các tài liệu chuyên đề được tách theo 13 mục gốc, loại bỏ một số dấu vết giao diện trích dẫn không có URL; không bổ sung kết quả thử nghiệm giả định.
