# Phát hiện cơ hội kinh doanh chênh lệch tỷ giá (Currency Arbitrage) bằng thuật toán Bellman-Ford

Đồ án cuối kỳ môn Cấu trúc dữ liệu và Giải thuật, Trường Công nghệ và Thiết kế, Đại học Kinh tế TP. Hồ Chí Minh.

Chương trình tìm các vòng đổi tiền sinh lời: đổi lần lượt qua vài đồng tiền rồi quay về đồng ban đầu mà thu được nhiều hơn số vốn bỏ ra. Thị trường được mô hình hóa bằng đồ thị có hướng: mỗi đồng tiền là một đỉnh, mỗi tỷ giá `r` là một cạnh có trọng số `w = -log(r × (1 - f))`, với `f` là phí mỗi lần đổi. Khi đó một vòng sinh lời tương ứng với một chu trình âm, và tìm được bằng Bellman-Ford.

## 1. Thành viên và phân công

Nhóm 2, mã học phần 26C1INF50900703. Giảng viên: TS. Huỳnh Văn Đức.

| Thành viên | Code phụ trách |
| :---- | :---- |
| Nguyễn Đức Tài Phát | Phần 1: `build`, `relax`, `bellman_ford` |
| Trần Đức Tin | Phần 1: `find_neg`, `cycle`, `rotate`, `arbitrage` |
| Nguyễn Hùng Long | Phần 2: class `FXGraph` |
| Lê Phương Linh | Phần 3: class `FXMarket`, kiểm thử |

## 2. Các file trong repo

| File | Nội dung |
| :---- | :---- |
| [`SourceCode_Nhom2.ipynb`](SourceCode_Nhom2.ipynb) | Toàn bộ source code, kèm kết quả chạy |
| [`Essay_Nhom2.pdf`](Essay_Nhom2.pdf) | Báo cáo đồ án |
| [`Slide_Nhom2.pdf`](Slide_Nhom2.pdf) | Slide thuyết trình (17 trang) |
| [`Script_Nhom2.docx`](Script_Nhom2.docx) | Script thuyết trình |
| [`requirements.txt`](requirements.txt) | Thư viện cần cài khi chạy trên máy |

Notebook gồm ba phần, phần sau dùng lại phần trước:

| Phần | Nội dung | Cấu trúc dữ liệu |
| :---- | :---- | :---- |
| 1 | Tự cài đặt Bellman-Ford, mỗi khối là một hàm | `list`, `dict` |
| 2 | Class `FXGraph` kế thừa `networkx.DiGraph`: vẽ đồ thị, dựng cây đường đi ngắn nhất, đối chiếu kết quả | đồ thị, cây |
| 3 | Class `FXMarket`: quản lý bảng tỷ giá, mô phỏng giao dịch, tính phí hòa vốn | `dict`, `FXGraph` |

## 3. Cách chạy

**Google Colab:** mở `SourceCode_Nhom2.ipynb` bằng File → Upload notebook, rồi chọn Runtime → Run all. Cell đầu tiên cài thư viện `bigtree` nên cần có Internet.

**Trên máy:**

```sh
pip install -r requirements.txt notebook
jupyter notebook SourceCode_Nhom2.ipynb
```

Các cell phải chạy lần lượt từ trên xuống.

## 4. Kết quả

Dữ liệu mẫu gồm 4 đồng tiền (USD, EUR, GBP, JPY) và 10 tỷ giá giả định.

Vòng sinh lời tìm được là **USD → EUR → GBP → USD**. Với vốn 1.000 USD:

| Phí mỗi lần đổi | Số tiền thu được | Kết quả |
| :---- | :---- | :---- |
| 0% | 1.004,82 USD | Lời 0,48% |
| 0,05% | 1.003,32 USD | Lời 0,33% |
| 0,10% | 1.001,81 USD | Lời 0,18% |
| 0,15% | 1.000,31 USD | Lời 0,03% |
| 0,20% | 998,81 USD | Không có vòng sinh lời |

- Ngưỡng phí hòa vốn: khoảng 0,16% mỗi lần đổi.
- Kết quả của nhóm trùng với `networkx` trong cả 5 trường hợp kiểm thử.
- Độ phức tạp: thời gian O(V × E), bộ nhớ O(V + E).

## 5. Hạn chế

- Tỷ giá là số giả định, phí như nhau cho mọi cặp tiền.
- Thuật toán chỉ trả về một vòng sinh lời, chưa chắc là vòng có lợi nhuận cao nhất.
