# Kiểm toán chỗ thua ở 300 s (12/11/2026)

Chỉ đọc dữ liệu đã có. Không chạy lại, không sửa solver. Nguồn: `results/rerun_records_20261102/records.csv`
và quỹ đạo từng lượt chạy trong `results/ges_sweep_20261102/run/*/result.json` (370 cặp seed, giai đoạn
`primary_t300`). Cấu hình đề xuất là F111111 (có pha GES), so với ALNS-Base (có pha GES).

## 1. Bảng so sánh theo giai đoạn

Mỗi lượt chạy có ba mốc: sau khi dựng lời giải ban đầu, ngay sau pha GES, và lúc kết thúc.

| Số xe ngay sau GES | Số xe lúc kết thúc | Số cặp |
|---|---|---|
| Bằng nhau | Bằng nhau | 338 |
| Hybrid ít hơn | Bằng nhau | 8 |
| Bằng nhau | Hybrid nhiều hơn (thua) | 8 |
| Hybrid nhiều hơn | Bằng nhau | 6 |
| Hybrid nhiều hơn | Hybrid nhiều hơn (thua) | 5 |
| Bằng nhau | Hybrid ít hơn (thắng) | 2 |
| Hybrid ít hơn | Hybrid ít hơn (thắng) | 2 |
| Hybrid ít hơn | Hybrid nhiều hơn (thua) | 1 |

Tổng: thắng 4, hoà 352, thua 14, khớp với Bảng 4 của bài.

- Ngay sau GES: bằng nhau 348 cặp, hybrid kém 11, hybrid hơn 11. Hai phía cân nhau.
- Sau GES, số lượt còn giảm được xe: hybrid 46, ALNS-Base 50, trên 370.
- Lời giải ban đầu của hybrid dùng ít xe hơn ở 295 cặp, nhưng sau GES lợi thế đó mất.

## 2. Chỗ thua nằm ở đâu

14 lượt thua chia làm hai loại.

**Loại 1, thua ngay trong pha GES (5 lượt):** R112 (1), RC106 (3), RC1_4_1 (1). Hai solver chạy cùng một pha cổ
điển, cùng seed, nhưng xuất phát từ hai lời giải ban đầu khác nhau, nên ra kết quả khác nhau. Chiều ngược lại
cũng xảy ra đúng bằng số lần (11 so với 11). Đây là nhiễu của pha GES, không liên quan tới phần học.

**Loại 2, thua sau pha GES (9 lượt):** R204 (2), R2_4_1 (3), RC2_2_5 (1), RC2_4_1 (3). Tất cả thuộc họ R2 và RC2
(cửa sổ thời gian rộng). ALNS-Base gỡ thêm được một xe sau GES, 7 trên 9 lần trong vòng 82 giây đầu, còn vòng
lặp chính của hybrid thì không.

Theo họ instance, trong các cặp có cùng số xe ngay sau GES:

| Họ | Số cặp | ALNS-Base gỡ thêm nhiều hơn | Hybrid gỡ thêm nhiều hơn |
|---|---|---|---|
| R2 và RC2 | 118 | 8 | 2 |
| C1, C2, R1, RC1 | 230 | 0 | 0 |

Instance thua nặng nhất: RC2_4_1, R2_4_1 và RC106, mỗi cái 3 trên 5 seed.

## 3. Những chẩn đoán đã bị loại

- "Kẹt trong pha đánh bóng sau giây 240": sai. Chỉ 1 trên 14 lượt thua có ALNS-Base giảm xe sau giây 240
  (RC2_4_1, seed 43, giây 285,6). Cột `captured_sec` là lần cải thiện cuối cùng, kể cả cải thiện quãng đường.
- "Không có GES thì thắng PyVRP-ILS": sai. F111111-blind so với PyVRP-ILS là -0,030 [-0,139; 0,089], và so với
  NeuroLKH-adapted là -0,135 [-0,236; -0,012], tức dùng nhiều xe hơn.

## 4. Điều đã xác nhận về cấu hình

Khi bật GES, cận dưới tải trọng thành "sàn" số xe, nên lối thoát "250 vòng không cải thiện" của pha tìm kiếm đầu
bị tắt. Trong phép đo chi phí (18 instance, 300 s), pha đầu chỉ kết thúc ở 6 instance; ở cả sáu instance R2 và
RC2 nó không kết thúc, và bộ điều khiển macro không ra quyết định nào. Điều này trùng với nơi xảy ra loại 2,
nhưng mới là trùng hợp về vị trí, chưa phải bằng chứng nhân quả. Bài báo đã nêu cơ chế này (commit 568f2d34).

## 5. Sự thật rút ra

Ở 300 s trên bộ benchmark này, số xe gần như do pha GES cổ điển quyết định: 338 trên 370 cặp giống hệt nhau ở
cả hai mốc. Sau GES chỉ còn rất ít xe để gỡ, nên vòng lặp chính, dù có học hay không, hầu như không còn gì để
thắng.

Hệ quả: không có lỗi nào mà sửa xong thì kết quả thành dương. Kể cả gỡ sạch 9 lượt thua loại 2, tỉ số chỉ thành
thắng 4, hoà 361, thua 5, vẫn là "không khác biệt rõ rệt".

## 6. Kế hoạch sửa

Cho bài đang nộp: không sửa solver. Việc cần làm đã xong (nêu cơ chế, giữ nguyên số liệu).

Cho nghiên cứu sau, mỗi lần một thay đổi, theo thứ tự:

1. Tái hiện loại 2 trên bộ instance phát triển họ R2 và RC2 (không dùng bộ test).
2. Thử đúng một thay đổi: trả lại lối thoát "không cải thiện" khi sàn là cận dưới tải trọng. Xem pha đầu có kết
   thúc không, macro và LAC có hoạt động không, và số xe có đổi không.
3. Nếu có tín hiệu: đóng băng protocol, thử một lần trên biến thể chưa dùng, như đã làm với Micro-DDQN.
4. Hướng lớn hơn: số xe được quyết định trong pha gỡ tuyến, nên phần học đáng đặt vào đó, và nên đo ở nơi GES
   chưa giải quyết hết (instance 600 đến 1000 khách, ngân sách ngắn hơn trên mỗi khách).

File này chưa commit.

## 7. Đào sâu thêm (13/11/2026): vì sao hybrid không gỡ thêm được xe

Ba cơ chế, đều đọc từ dữ liệu đã có. Không chạy thêm gì cho phần này.

**7.1 Tốc độ vòng lặp.** Ước lượng từ quỹ đạo: số vòng lặp giữa lần cải thiện đầu tiên và lần cải thiện cuối
cùng ghi trong vòng lặp chính, chia cho thời gian giữa hai lần đó. Chỉ dùng 536 trên 740 lượt chạy có hai lần
cải thiện cách nhau ít nhất 5 giây. Trung vị theo từng lượt chạy ở 300 s:

| Số khách | Hybrid (vòng/giây) | ALNS-Base (vòng/giây) | Tỉ lệ |
|---|---|---|---|
| 100 | 23,3 | 661,6 | 28,4 lần |
| 200 | 19,4 | 266,6 | 13,8 lần |
| 400 | 9,1 | 42,8 | 4,7 lần |

Theo họ: C1 4,7 lần; C2 2,6; R1 13,7; R2 49,0; RC1 16,4; RC2 33,5. Bài báo làm tròn thành khoảng 28, 14 và 5
lần, và 49 và 34 lần trên R2 và RC2. Đây là ước lượng, không phải tổng số vòng (các lượt chạy sweep không ghi
tổng). Con số của hybrid cùng cỡ với phép đo chi phí (17,8; 14,5; 6,5 vòng/giây tính trên cả 300 s). Con số
"chi phí mỗi vòng cao hơn 1,5 đến 4 lần" mà Phản biện 1 trích là từ bản thảo gốc của nhóm; mức đo được cao hơn
thế, rõ nhất ở 100 và 200 khách.

Số liệu: `results/rerun_records_20261102/analysis/iteration_rate_t300.csv`, tính bằng
`scripts/iteration_rate_t300.py`. Bản đầu của mục này dùng một cách ước lượng khác (26,5; 12,0; 5,0 lần); bảng
trên dùng đúng cách ước lượng trong bài.

**7.2 Thời gian đi đâu.** Khi số xe còn trên cận dưới tải trọng, mỗi lần tái tổ hợp định kỳ chạy cả lưới phạt
để tìm cách bớt xe (mã: `td_only=(nv_cap <= _bks_nv)`). Trong phép đo chi phí, trung vị là 3,3 lần gọi set
partitioning trên 100 vòng lặp khi số xe trên cận, so với 0,8 khi đã chạm cận. Ví dụ: R201 dùng 68% ngân sách
cho set partitioning và 2% cho phá-sửa; R2_2_1 là 61% và 7%; RC201 là 66% và 7%. ALNS-Base dùng toàn bộ thời
gian cho phá-sửa.

**7.3 Phần học có bao nhiêu mẫu.** Bộ điều khiển macro chỉ quyết định ở đầu mỗi đoạn 100 vòng, và chỉ khi đã
có ít nhất 12 vòng không cải thiện. Trong 18 lượt đo chi phí, trung vị là **4,5 quyết định mỗi lượt chạy 300 s**;
11 trên 18 lượt có từ 10 quyết định trở xuống; cả sáu instance R2 và RC2 có 0. Trên R2 và RC2 mỗi lượt chỉ có
18 đến 31 đoạn, và quãng đường vẫn cải thiện đều, nên điều kiện không bao giờ thoả.

**Ghép lại.** Trên R2 và RC2, hybrid chạy ít vòng hơn ALNS-Base 34 đến 49 lần, dành phần lớn thời gian cho set
partitioning, macro không ra quyết định nào, và LAC bị tắt. Vòng lặp chính của nó gần như không có cơ hội gỡ
chiếc xe mà ALNS-Base gỡ được nhờ số vòng lặp. Đó là lời giải thích khớp nhất với 9 lượt thua sau GES.

**Kết quả phép thử một dòng (xem `results/phase1_exit_diagnostic_20261112/README.md`).** Trả lại lối thoát của
pha đầu làm LAC hoạt động ở một instance phát triển, nhưng số xe không đổi ở cả 6 cặp. Lối thoát đó không phải
đòn bẩy; chi phí của set partitioning và số vòng lặp mới là thứ đáng thử tiếp.
