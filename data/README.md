# Dữ liệu nguồn, quy trình làm sạch và phân chia tập huấn luyện

Thư mục này quản lý thông tin cửa hàng gốc cùng toàn bộ các tập dữ liệu huấn luyện và kiểm định đã được tiền xử lý sạch, chống rò rỉ dữ liệu thời gian ở 3 tỷ lệ chia.

## Cấu trúc thư mục
- `data_nguon/store.csv`: Thông tin tĩnh của 1.115 cửa hàng Rossmann. Để chạy lại từ đầu notebook `01`, tải thêm tệp `train.csv` (1.017.209 bản ghi giao dịch ngày giai đoạn 01/2013 – 07/2015) từ [Kaggle Rossmann Store Sales](https://www.kaggle.com/c/rossmann-store-sales/data) và đặt vào `data/data_nguon/train.csv`.
- `train/`: Chứa 3 tập huấn luyện đã tách theo thứ tự thời gian tăng dần: `train_4_1.csv` (30.644 dòng), `train_7_3.csv` (26.814 dòng) và `train_6_4.csv` (22.983 dòng).
- `test/`: Chứa 3 tập kiểm định tương ứng `test_4_1.csv` (7.662 dòng), `test_7_3.csv` (11.492 dòng), `test_6_4.csv` (15.323 dòng) và tệp dự báo tốt nhất `best_val_predictions_4_1.csv` phục vụ quy đổi lịch trực nhân sự 14 ngày.

## Quy trình làm sạch và lấy mẫu chống rò rỉ
1. Loại bỏ 181 cửa hàng thiếu chuỗi thời gian: gồm 180 cửa hàng bị khuyết hoàn toàn 6 tháng cuối năm 2014 (Bavaria Gap) và 1 cửa hàng thiếu ngày, đảm bảo không đứt quãng khi tạo biến trễ 14, 21 và 28 ngày.
2. Dùng năm 2013 làm vùng đệm tính biến trễ cùng thứ trong tuần, sau đó lọc giai đoạn sạch 01/2014 – 07/2015 và loại bỏ các ngày đóng cửa hoặc không có khách.
3. Lấy mẫu phân tầng 80 cửa hàng (seed 42) bảo toàn đúng cơ cấu `StoreType` của toàn chuỗi: loại a (44 cửa hàng, 55,00%), loại d (23 cửa hàng, 28,75%), loại c (11 cửa hàng, 13,75%) và loại b mở xuyên Chủ nhật (2 cửa hàng, 2,50%), thu được 38.306 bản ghi sạch với 0 giá trị thiếu.

## Bộ 24 đặc trưng đầu vào và 12 đặc trưng lõi cho PCA

| Nhóm đặc trưng | Số chiều | Danh sách biến |
| :--- | :---: | :--- |
| Thời gian và lịch | 6 | `Year`, `Month`, `Day`, `DayOfWeek`, `WeekOfYear`, `IsWeekend` |
| Khuyến mãi và kỳ nghỉ | 5 | `Promo`, `Promo2`, `PromoOpen`, `IsPromoMonth`, `SchoolHoliday` |
| Cạnh tranh và cửa hàng | 3 | `Assortment_Ord`, `LogCompetitionDist`, `CompetitionOpen` |
| Lịch sử an toàn ($\ge 14$ ngày) | 4 | `Customers_Lag_14`, `Customers_Lag_21`, `Customers_Lag_28`, `Store_Train_Mean_Customers` |
| Mã hóa nhị phân | 6 | `StoreType` (3 cột), `StateHoliday` (1 cột), `PromoInterval` (2 cột) |

Trong đó, 12 đặc trưng lõi chọn cho PCA gồm 4 biến lịch sử an toàn, 5 biến lịch (loại `Year` để tránh trôi dạt thời gian), `Promo`, `LogCompetitionDist` và `StoreType_b`, giúp 7 thành phần chính giữ trên 94,8% phương sai trên cả 3 tỷ lệ chia.

## Ba tỷ lệ chia theo thời gian

| Tỷ lệ chia | Số dòng Train | Số dòng Validation | Mốc thời gian cắt |
| :---: | :---: | :---: | :---: |
| 4:1 (80:20) | 30.644 | 7.662 | 08/04/2015 |
| 7:3 (70:30) | 26.814 | 11.492 | 09/02/2015 |
| 6:4 (60:40) | 22.983 | 15.323 | 11/12/2014 |
