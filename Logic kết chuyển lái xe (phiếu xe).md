# Logic kết chuyển lái xe (phiếu xe) – NM Chư Sê

Cập nhật 29/12/2026. Áp dụng cho trang Giao nhận mủ → Tổng tháng. Công thức kết chuyển tính cho NM Chư Sê; NM Thành Công hiện chưa có kết chuyển.

## 1. Mục tiêu
Từ sản lượng thực tế lái xe chở được, tách ra phần bị giữ lại (kết chuyển, KC) và phần còn lại, khớp với số KC của từng đội – khu vực (KV).

## 2. Dữ liệu vào
| Dữ liệu | Nguồn trên app | Trường dùng |
|---|---|---|
| Phiếu xe đã xác nhận (bỏ phiếu thu mua) | Giao nhận mủ | ngày, lái xe, số phiếu, đội, KV, kg mủ nước |
| DRC theo đội – KV – ngày | Bản chốt kết chuyển | drc |
| KC quy khô theo đội – KV – ngày | Bản chốt kết chuyển | splitDry |
| Z1 theo ngày | Trang Kết chuyển | z1 |

Kg phiếu chở nhiều KV: lấy kg nhà máy xác nhận, chia theo tỉ lệ kg đội ghi của từng dòng KV.

## 3. Công thức (theo từng ngày)
| Bước | Công thức |
|---|---|
| B1. Tỷ lệ giữ lại | Z1 / Tổng quy khô ngày |
| B2. KC quy khô đội–KV (app đã chốt) | quy khô đội–KV × Z1 / Σ quy khô các đội–KV |
| B3. QK dòng phiếu | kg mủ nước dòng phiếu × DRC đội–KV |
| B4. KC quy khô dòng phiếu | KC QK đội–KV × QK dòng phiếu / Σ QK các dòng phiếu cùng đội–KV |
| B5. KC mủ nước (giữ lại) | KC QK dòng phiếu / DRC |
| B6. KC của lái xe | Σ các dòng phiếu của lái trong ngày |
| B7. Còn lại | Thực tế − Kết chuyển (cả mủ nước và quy khô) |

**Vì sao B4 chia theo KC của đội–KV, không nhân thẳng tỷ lệ ở B1:** app làm tròn kg và quy khô của từng đội–KV trước khi chia Z1. Nhân thẳng tỷ lệ vào từng phiếu sẽ lệch lẻ so với đội. Chia theo B4 thì:
- Σ KC QK các lái trong ngày = Z1.
- Σ KC QK các phiếu cùng đội–KV = KC QK đội–KV.

## 4. Ví dụ: Trần Viết Duy, 02/12
Z1 = 3.000; tổng quy khô ngày = 9.442; tỷ lệ = 31,77%.

| Phiếu | Đội – KV | Mủ nước | DRC | QK phiếu | QK cùng đội–KV | KC QK đội–KV | KC QK phiếu | KC mủ nước |
|---|---|---|---|---|---|---|---|---|
| GN-2612-0018 | Ia Tiêm – KV1 | 1.237 | 20% | 247,40 | 247,40 | 78,48 | 78,48 | 392,40 |
| GN-2612-0026 | Ia Glai – KV3 | 2.547 | 22,5% | 573,08 | 640,80 | 203,66 | 182,14 | 809,53 |
| Tổng | | 3.784 | | 820,48 | | | 260,62 | 1.201,93 |

Còn lại: mủ nước 3.784 − 1.201,93 = 2.582,07; quy khô 820,48 − 260,62 = 559,86.

## 5. Quy tắc hiển thị
- Chỉ mủ nước bị kết chuyển; mủ đông giữ nguyên.
- Bảng kết chuyển: ngày chưa có Z1 (hoặc Z1 = 0) để trống.
- Không làm tròn trong tính toán; chỉ làm tròn khi hiển thị (tổng có thể lệch 1 kg so với cộng tay).
- Đổi Z1 hoặc chốt lại kết chuyển thì KC lái xe tính lại theo bản chốt mới nhất.

### Gộp nhà máy
- Admin tổng, phòng TC-LĐ - Tiền lương, phòng Kỹ thuật, Ban lãnh đạo: bộ lọc Nhà máy mặc định **Tất cả**, số gộp thành toàn công ty, không tách theo nhà máy.
- Muốn xem riêng thì chọn Chư Sê hoặc Thành Công.
- Áp dụng cho cả thẻ số, bảng theo lái xe, bảng theo đội và bảng theo ngày.

### KCS Ẩn/Hiện kết chuyển
- Dùng nút **Ẩn/Hiện** đã có trong menu ☰ của KCS admin, không thêm nút mới.
- **Quy tắc chốt (29/12):** chỉ KCS admin có nút. Khi Ẩn, mọi thứ liên quan đến kết chuyển bị ẩn với mọi tài khoản khác, kể cả tài khoản được phân quyền xem và tài khoản quản trị. Code hiện tại đang cho quản trị luôn thấy tab, cần bỏ ngoại lệ này.
- Hiện trạng app (đọc code 29/12): nút này chỉ ẩn 2 tab Kết chuyển, Phân bổ của chính tài khoản KCS admin, nhớ theo trình duyệt (`kcShow`); tài khoản khác được phân quyền xem vẫn thấy. Cần dev mở rộng theo các dòng dưới.
- Khi Ẩn, toàn bộ phần liên quan kết chuyển bị ẩn với mọi tài khoản: cột và bảng kết chuyển, còn lại của lái xe; trang Kết chuyển; báo cáo nhanh kết chuyển; trang Phân bổ (kể cả file Excel xuất ra).
- Khi làm thật: lưu một cờ chung trên server, kiểm tra quyền ở cả API. Bản mẫu HTML chỉ ẩn trên trình duyệt đang bấm.
- Đã chốt 29/12: trong Báo cáo P.QLKT, khi Ẩn thì dòng **Báo TĐ** (từng đơn vị) và **Báo Tập đoàn** để trống (số ngày, lũy kế, % hoàn thành), cả màn hình và Excel; không thay bằng số thực tế.

## 6. Phân bổ (trả lại) – chưa có số liệu, áp dụng khi phát sinh
- Trả lại đúng lái đã bị giữ, trong cùng đội – KV.
- PB của lái = PB đội–KV × số đang giữ của lái / tổng đang giữ của đội–KV.
- Đang giữ = Σ KC − Σ PB (lũy kế, tính bằng quy khô).
- PB mủ nước = PB quy khô / DRC.
- Còn lại = Thực tế − Kết chuyển + Phân bổ.

## 7. Đối soát tháng 12 (đến 28/12)
- 12 ngày có kết chuyển: 02–07 và 23–28.
- Σ Z1 = 81.000 kg quy khô = Σ KC quy khô các lái.
- KC mủ nước = 365.319 kg; còn lại = 1.723.418 kg (thực tế 2.088.737 kg).
- 192 dòng đội–KV × ngày: kg và quy khô cộng từ phiếu khớp bản chốt (sai số do làm tròn của app).

## 8. Khác với tài liệu "Lái xe - mủ kết chuyển giữ lại"
Tài liệu đó chia theo tỉ trọng kg đội ghi trong ngày – tổ (view BigQuery). Bản này chia theo quy khô từng dòng phiếu trong đội–KV, dùng kg nhà máy xác nhận và bản chốt trên app. Cần chốt một cách dùng chính thức để hai nơi không ra hai số.
