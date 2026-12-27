# Phụ lục điện tử của đồ án “Nghiên cứu tích hợp LLM trên Wazuh”

**Ngô Tuấn Anh · 2026 · Bản tóm lược v1.0.0**

[Mở phụ lục điện tử (PDF, 4 trang)](Phu-luc-dien-tu.pdf)

Tài liệu tóm lược cách đối chiếu kết quả truy vấn qua MCP Server với cảnh báo trên Wazuh và nhật ký nguồn. Mỗi phần nêu căn cứ kiểm chứng và giới hạn của kết luận. Số mục, hình và bảng ở cột cuối dưới đây thuộc Chương 3 của đồ án.

## Tra cứu theo nội dung

| Phần | Trang PDF | Nội dung | Vị trí trong đồ án |
| --- | ---: | --- | --- |
| A | 1 | Đối chiếu ba cảnh báo khi truy vấn trực tiếp và qua Claude Desktop | Mục 3.2.1, Hình 3.2a và Hình 3.2b |
| B | 2 | Giải thích hai cách đếm cảnh báo khi phát lại dữ liệu APT29 Day 1 | Mục 3.2.3 và 3.6, Hình 3.6 và Bảng 3.4 |
| C | 3 | Đối chiếu cảnh báo trên máy chủ IIS với các sự kiện Windows 7045, 1116 và 1117 | Mục 3.4.3, Bảng 3.3 |
| D | 4 | Xác định giới hạn của kết luận từ cảnh báo Shellshock | Mục 3.5, Hình 3.21–3.25 |

Bốn phần được sắp xếp theo nội dung kiểm chứng. Phần A trình bày phép thử kết nối dùng chung. Với kịch bản Windows Server tại mục 3.3, phạm vi truy vấn và diễn biến sự kiện được trình bày trực tiếp tại Hình 3.13–3.17 của đồ án.

## Phạm vi sử dụng

Các bảng trong tệp PDF được đánh số riêng từ 1 đến 4. Bản tóm lược chỉ gồm kết quả tổng hợp, không kèm ảnh chụp màn hình gốc, nhật ký thô hay tệp cấu hình hệ thống.

Khi đọc phần B, cần phân biệt 24 cảnh báo được lọc theo nhãn lượt phát lại với 19 cảnh báo được lọc theo thời gian trong tập kết quả truy vấn. Chênh lệch này chưa đủ để tính tỷ lệ bỏ sót.

## Phần mềm và dữ liệu sử dụng

- Gianluca Brigandi. [mcp-server-wazuh](https://github.com/gbrigandi/mcp-server-wazuh). Đồ án sử dụng phiên bản 0.3.0.
- Roberto Rodriguez. [Security Datasets, APT29, Host Day 1](https://github.com/OTRF/Security-Datasets/blob/master/datasets/compound/apt29/README.md). Open Threat Research Forge, 2020.

Người thực hiện đồ án tổng hợp các bảng đối chiếu từ kết quả thực nghiệm trong môi trường nghiên cứu.
