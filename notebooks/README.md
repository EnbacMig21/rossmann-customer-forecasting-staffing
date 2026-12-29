# Hệ thống 5 notebook thực nghiệm

Các notebook được thiết kế theo trình tự khép kín với cùng hạt giống `RANDOM_STATE = 42` để đảm bảo tái lập hoàn toàn toàn bộ bảng kết quả và 16 biểu đồ trong thư mục `reports/`.

## Thứ tự chạy và nội dung từng notebook

1. [`01_eda_and_preprocessing.ipynb`](./01_eda_and_preprocessing.ipynb)
   - Kiểm tra dữ liệu thô, loại 181 cửa hàng thiếu ngày (gồm 180 cửa hàng Bavaria Gap) và lấy mẫu phân tầng 80 cửa hàng theo `StoreType` (38.306 bản ghi mở cửa sạch).
   - Tạo bộ 24 đặc trưng chống rò rỉ dữ liệu thời gian, chia 3 tỷ lệ 4:1, 7:3, 6:4 và lưu vào `data/train/`, `data/test/`.
   - Xuất 4 biểu đồ khám phá (`eda_01` đến `eda_04`) và bảng kiểm chứng chuẩn hóa `nb01_scaling_stats_4_1.csv`.

2. [`02_dimensionality_reduction_and_clustering.ipynb`](./02_dimensionality_reduction_and_clustering.ipynb)
   - Thực hiện PCA trên 12 đặc trưng lõi (7 trục giữ 94,90% phương sai trên tỷ lệ 4:1) và LDA theo 7 mức phân vị trên tập Train (6 trục).
   - Thực hiện phân cụm không giám sát K-Means và GMM sau khi loại bỏ cột mục tiêu `Customers` với $K \in \{3, 4, 5, 6\}$, chọn $K = 4$ và đối chiếu hồ sơ kinh doanh từng cụm.
   - Xuất 5 biểu đồ (`nb02_01` đến `nb02_05`) và 3 bảng tổng hợp CSV.

3. [`03_regression_models.ipynb`](./03_regression_models.ipynb)
   - Huấn luyện trên miền logarit $\tilde{y} = \ln(1 + y)$ cho 6 mô hình: OLS, Ridge, Lasso, K-NN ($K = 15$), MLP kèm điều chuẩn $L_2$ và dừng sớm, và Random Forest.
   - Thực nghiệm đủ 54 kịch bản (3 tỷ lệ chia × 3 không gian 24D, PCA 7D, LDA 6D × 6 mô hình), phân tích tương quan phần dư và lưu dự báo tốt nhất tỷ lệ 4:1.
   - Xuất 3 biểu đồ (`nb03_01` đến `nb03_03`) và 2 bảng kết quả CSV.

4. [`04_classification_and_staffing.ipynb`](./04_classification_and_staffing.ipynb)
   - Rời rạc hóa `Customers` thành 3 mức ca trực cân bằng (khoảng 33,3% mỗi nhóm, khớp ngưỡng trên tập Train: Ca 0 $\le 613$, Ca 1 từ 614 đến 861, Ca 2 $> 861$ khách).
   - So sánh GaussianNB, HybridNB và SoftMax Regression trên 3 không gian 24D, PCA 7D và LDA 2D.
   - Quy đổi lịch trực 14 ngày (18/07 – 31/07/2015) cho 2 cửa hàng mẫu: cửa hàng 87 (loại a, nghỉ Chủ nhật) và cửa hàng 335 (loại b, mở xuyên Chủ nhật).
   - Xuất 3 biểu đồ (`nb04_01` đến `nb04_03`) và 4 bảng CSV.

5. [`05_staffing_schedule_all_stores.ipynb`](./05_staffing_schedule_all_stores.ipynb)
   - Mở rộng quy đổi và đánh giá lịch trực nhân sự 14 ngày trên toàn bộ 80 cửa hàng mẫu (964 ngày mở cửa thực tế) với định mức phục vụ $M = 50$ lượt khách/nhân viên/ngày.
   - Xuất biểu đồ đánh giá toàn chuỗi (`nb05_01`) và 3 bảng thống kê CSV theo từng cửa hàng và từng loại cửa hàng.
