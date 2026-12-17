# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** Cao Thùy Châm
**Lớp:** CNTT 18-05 
**Mã sinh viên:** 1871020085
**Dữ liệu:** transactions_demo.csv / online_retail.csv  
**Link mã nguồn (nếu có):** https://github.com/caothuycham/LAB_1

## 1. Làm sạch và tạo giỏ hàng
- Số dòng trước/sau làm sạch: 152 / 149
- Vì sao phải loại bỏ hóa đơn hủy và số lượng âm? Đây không phải giao dịch mua thật. Nếu giữ lại sẽ làm sai support và confidence.
- Kích thước ma trận basket (hóa đơn × sản phẩm): 40 × 9
- Ý nghĩa của giá trị 0 và 1: 1 là hóa đơn có sản phẩm, 0 là không có.
  
5 hàng đầu của ma trận basket:

| InvoiceNo | Apples | Bread | Butter | Coffee | Cookies | Eggs | Milk | Rice | Tea |
|---|---|---|---|---|---|---|---|---|---|
| 600001 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600002 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600003 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| 600004 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 600005 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
## 2. Năm luật kết hợp đáng chú ý

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---|---|---|---:|---:|---:|
| 1 | Butter | Bread | 0.350 | 1.000 | 2.00 |
| 2 | Bread | Butter | 0.350 | 0.700 | 2.00 |
| 3 | Coffee | Milk | 0.250 | 1.000 | 3.08 |
| 4 | Eggs | Rice | 0.200 | 1.000 | 4.00 |
| 5 | Coffee, Tea | Milk | 0.200 | 1.000 | 3.08 |

## 3. Thử thay đổi min_support

| min_support | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

**Nhận xét:** Tăng min_support thì một tập sản phẩm phải xuất hiện trong ít nhất 8 hóa đơn thay vì 4, nên ít tập mục đạt hơn và số luật giảm.

Luật Bread → Tea có confidence 0.80 nhưng lift 1.00, vì Tea vốn đã có trong 80% hóa đơn. Vì vậy cần xem cả lift.

## 4. Diễn giải 2 luật
- Luật 1: Butter → Bread: 35% hóa đơn có cả bơ và bánh mì. Mọi hóa đơn có bơ đều có bánh mì.
- Luật 2: Coffee → Milk: 25% hóa đơn có cả cà phê và sữa. Mọi hóa đơn có cà phê đều có sữa.

Hai luật chỉ cho thấy sản phẩm hay được mua cùng nhau, không chứng minh nguyên nhân.
## 5. Đề xuất và giới hạn
- **Đề xuất một hành động bán lẻ:** Trưng bày bơ cạnh bánh mì và thử combo giá ưu đãi, theo dõi doanh số trong 2–4 tuần.
- **Dựa vào luật nào và vì sao:** Butter → Bread, vì support 0.35 (phổ biến) và lift 2.00 (liên hệ dương).
- **Một hạn chế của kết luận:** Dữ liệu giả lập, chỉ 40 hóa đơn và 9 sản phẩm, chưa đại diện cho thực tế.