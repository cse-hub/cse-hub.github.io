# Format ngân hàng câu hỏi cho Quiz trên lớp

Đặt một file `.json` trong repo GitHub **public**, rồi dán link file đó vào ô *Nguồn câu hỏi*
(link dạng `https://github.com/<user>/<repo>/blob/<branch>/<path>.json` sẽ được tự đổi sang link raw).

File có thể là một mảng câu hỏi, hoặc một object `{ "questions": [ ... ] }`.

## Câu hỏi thường

```json
{
  "id": "pq-1",
  "chapter": "Chương 1 - Trực quan hóa dữ liệu",
  "topic": "Power Query",
  "bloom_name": "Ghi nhớ",
  "question": "Ba giai đoạn chính trong quy trình ETL là gì?",
  "options": ["Extract – Transform – Load", "Input – Process – Output", "Design – Build – Test", "Collect – Clean – Store"],
  "answer": "A"
}
```

| Trường | Bắt buộc | Ý nghĩa |
|---|---|---|
| `question` | ✓ | Nội dung câu hỏi |
| `options` | ✓ | 2–6 đáp án |
| `answer` hoặc `correct_index` | ✓ | Đáp án đúng: chữ `"A"`–`"F"`, số thứ tự (bắt đầu từ 0), hoặc chính nội dung đáp án |
| `id` | | Mã câu hỏi (nên có và không đổi: mã phiên + `id` quyết định giá trị các biến) |
| `chapter`, `topic`, `bloom_name` | | Dùng để lọc ở màn hình cài đặt |
| `minutes` | | Thời gian riêng cho câu này (ghi đè cài đặt chung), vd. `4` hoặc `1.5` |
| `shuffle` | | `false` = giữ nguyên thứ tự đáp án (vd. câu có "Cả A và B đều đúng") |
| `explain` | | Giải thích, hiện ở màn hình đáp án cuối phiên |

## Câu hỏi có biến số

Thêm trường `vars`. Mỗi phiên (mã 6 ký tự) sinh ra một bộ giá trị: **cùng mã ra cùng giá trị**,
**đổi mã ra bộ số mới**.

```json
{
  "id": "be-1",
  "topic": "Điểm hòa vốn",
  "vars": {
    "F": { "min": 40, "max": 120, "step": 5 },
    "p": { "min": 50, "max": 90, "step": 5 },
    "v": { "min": 20, "max": 45, "step": 5 },
    "r": { "choose": [0.08, 0.1, 0.12] },
    "m": "p - v"
  },
  "where": "p - v >= 10",
  "question": "Định phí {F} triệu, giá bán {p} nghìn/sp, biến phí {v} nghìn/sp. Sản lượng hòa vốn?",
  "options": ["{= ceil(F*1000/m) :0}", "{= ceil(F*1000/p) :0}", "{= ceil(F*1000/v) :0}", "{= ceil(F*1000/(p+v)) :0}"],
  "correct_index": 0
}
```

**Khai báo biến** (theo thứ tự, biến sau dùng được biến trước):

- `{ "min": a, "max": b }`: số nguyên ngẫu nhiên từ a đến b
- `{ "min": a, "max": b, "step": 0.1 }`: số ngẫu nhiên theo bước nhảy
- `{ "choose": [ ... ] }` hoặc `[ ... ]`: chọn một giá trị trong danh sách
- `"p - v"` (chuỗi): biến được tính từ các biến khác

**`where`**: điều kiện mà bộ giá trị phải thỏa (nếu không thỏa thì trang sinh lại). Trang cũng tự sinh lại
nếu các đáp án bị trùng nhau.

**Chèn vào câu hỏi / đáp án / explain:**

- `{F}`: giá trị biến; `{F:2}` thì làm tròn 2 chữ số thập phân
- `{= biểu thức}`: tính toán; `{= biểu thức :1}` thì làm tròn 1 chữ số

Biến số trong câu hỏi được tô màu cam khi trình chiếu.

**Đáp án đúng phụ thuộc biến:** `correct_index` có thể là một biểu thức, ví dụ
`"correct_index": "sig < 0.05 ? 0 : 1"` (nhớ để khoảng trắng quanh dấu `:` trong biểu thức `? :`).

**Hàm dùng được:** `+ - * / % ( )`, so sánh, `round(x, d)`, `floor`, `ceil`, `abs`, `min`, `max`, `sqrt`,
`pow`, `log`/`ln`, `log10`, `exp`, `PI`, `sum(...)`, `avg(...)`,
`npv(r, c1, c2, ...)` (giống hàm NPV của Excel: dòng tiền đầu tiên chiết khấu 1 kỳ), `pmt(r, n, pv)`.
Biểu thức không được chứa dấu nháy hay ngoặc vuông.

Khi tải file, trang chạy thử tất cả câu có biến và báo lỗi (nếu có) ngay ở màn hình cài đặt.

Xem ví dụ đầy đủ: [`sample-bank.json`](sample-bank.json).

## Trường bổ sung (tùy chọn)

Cấp bộ câu hỏi:

| Trường | Ý nghĩa |
|---|---|
| `draw` | `{"chủ đề": số câu, ...}`: mỗi phiên lấy đúng số câu của từng chủ đề, theo thứ tự khai báo (lấy cả câu không có biến số) |
| `hint_after` | Số giây trước khi hiện gợi ý (mặc định 60). Giá trị nhỏ hơn 1 là tỷ lệ thời gian câu |

Cấp câu hỏi:

| Trường | Ý nghĩa |
|---|---|
| `hints` | Gợi ý công thức, hiện sau `hint_after` giây (phím H để hiện ngay). Để `""` thì câu không có gợi ý. `{R}` = vùng dữ liệu của câu trong sheet DuLieu, `{R3}` = ô quan sát thứ 3 |
| `data` | `{"label": "...", "vars": ["x1", ...]}`: giá trị các biến được ghi vào sheet DuLieu của answer sheet, mỗi câu một cột |
