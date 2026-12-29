# Phân tích kết quả, kể chuyện qua dữ liệu và đề xuất vận hành

Thư mục này tổng hợp toàn bộ 16 biểu đồ PNG tại [`figures/`](./figures/), 13 bảng kết quả CSV tại [`tables/`](./tables/), cùng toàn văn [báo cáo tiểu luận PDF](./NguyenVanBinh_32_report.pdf) và [slide thuyết trình PDF](./NguyenVanBinh_32_slides.pdf).

## Danh mục nội dung
- [Tổng quan phân phối lượt khách, mùa vụ và khuyến mãi](#tổng-quan-phân-phối-lượt-khách-mùa-vụ-và-khuyến-mãi)
- [Phát hiện 1: Phân khúc 4 nhóm hành vi cửa hàng và chênh lệch giỏ hàng](#phát-hiện-1-phân-khúc-4-nhóm-hành-vi-cửa-hàng-và-chênh-lệch-giỏ-hàng)
- [Phát hiện 2: Đối sánh 54 kịch bản hồi quy và hiện tượng trôi dạt thời gian](#phát-hiện-2-đối-sánh-54-kịch-bản-hồi-quy-và-hiện-tượng-trôi-dạt-thời-gian)
- [Phát hiện 3: Phân loại 3 mức ca trực và tác động trực giao hóa của PCA](#phát-hiện-3-phân-loại-3-mức-ca-trực-và-tác-động-trực-giao-hóa-của-pca)
- [Phát hiện 4: Đánh giá lịch trực nhân sự 14 ngày trên toàn chuỗi 80 cửa hàng](#phát-hiện-4-đánh-giá-lịch-trực-nhân-sự-14-ngày-trên-toàn-chuỗi-80-cửa-hàng)
- [Đề xuất tối ưu hóa vận hành chuỗi cửa hàng](#đề-xuất-tối-ưu-hóa-vận-hành-chuỗi-cửa-hàng)

---

## Tổng quan phân phối lượt khách, mùa vụ và khuyến mãi

Trên 38.306 bản ghi mở cửa sạch của 80 cửa hàng phân tầng, lượt khách ngày có độ lệch dương rất lớn (2,69) do nhóm siêu cửa hàng loại b thường xuyên đón trên 4.000 lượt khách/ngày và mở cửa xuyên Chủ nhật. Phép biến đổi $\ln(1 + \text{Customers})$ đưa phân phối về dạng gần đối xứng với độ lệch còn 0,61, tương thích trực tiếp với thước đo sai số tỷ lệ RMSPE.

<p align="center">
  <img width="48%" src="./figures/eda_01_customers_distribution.png" alt="Phân phối lượt khách trước và sau biến đổi logarit">
  <img width="48%" src="./figures/eda_02_seasonality_by_storetype.png" alt="Chu kỳ mùa vụ theo loại cửa hàng">
  <br><i>Hình 1: Phân phối lượt khách theo ngày và nhịp mùa vụ theo từng loại cửa hàng StoreType.</i>
</p>

Khi có chương trình khuyến mãi (`Promo = 1`), lượng khách trung bình tăng thêm 20,97% (từ 772,85 lên 934,95 khách/ngày; trung vị tăng từ 656 lên 807), đồng thời giá trị giỏ hàng trung bình tăng thêm 14,37% (từ 8,63 lên 9,87 EUR/khách). Lượt khách thực tế tương quan rất mạnh với các biến trễ cùng thứ 14 ngày ($r = 0,93$), 28 ngày ($r = 0,92$) và 21 ngày ($r = 0,90$).

<p align="center">
  <img width="48%" src="./figures/eda_03_promo_impact_basket.png" alt="Tác động của khuyến mãi đến lượng khách và giỏ hàng">
  <img width="48%" src="./figures/eda_04_correlation_heatmap.png" alt="Ma trận tương quan các biến đặc trưng">
  <br><i>Hình 2: Tác động của khuyến mãi lên lượt khách, giỏ hàng và ma trận tương quan đặc trưng.</i>
</p>

---

## Phát hiện 1: Phân khúc 4 nhóm hành vi cửa hàng và chênh lệch giỏ hàng

Trên 12 đặc trưng lõi, 7 thành phần chính PCA bảo toàn tới 94,90% phương sai (tỷ lệ 4:1) và tách biệt rõ cụm siêu cửa hàng loại b. Khi áp dụng phân cụm không giám sát K-Means và GMM sau khi loại bỏ hoàn toàn biến mục tiêu `Customers`, cấu hình $K = 4$ đạt cực đại hệ số Silhouette (0,1435 ở K-Means) và cho ra 4 phân khúc cửa hàng mang ý nghĩa kinh doanh cực kỳ sắc nét:

<p align="center">
  <img width="48%" src="./figures/nb02_01_scree_pca_vs_lda.png" alt="Phương sai giải thích PCA và LDA">
  <img width="48%" src="./figures/nb02_05_clusters_on_pca2d.png" alt="4 cụm hành vi cửa hàng trên mặt phẳng PC1-PC2">
  <br><i>Hình 3: Đối sánh phương sai PCA và LDA cùng 4 phân khúc hành vi cửa hàng trên mặt phẳng PC1–PC2.</i>
</p>

| Cụm | Số mẫu | Lượt khách TB ($\pm$ ĐLC) | Giỏ hàng EUR ($\pm$ ĐLC) | Tỷ lệ Promo | Tỷ lệ Promo2 | Đặc trưng vận hành |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Cụm 0 | 2.780 | 1.975,82 ($\pm$ 678,93) | 6,68 ($\pm$ 1,47) | 0,45 | 0,44 | Siêu cửa hàng trung tâm, lưu lượng gấp gần 3 lần nhưng giỏ nhỏ, cần ưu tiên quầy thu ngân nhanh |
| Cụm 1 | 3.060 | 697,61 ($\pm$ 294,79) | 9,45 ($\pm$ 2,64) | 0,46 | 1,00 | Cửa hàng khu dân cư tham gia đầy đủ Promo2 chu kỳ 1 |
| Cụm 2 | 15.931 | 773,64 ($\pm$ 258,48) | 8,89 ($\pm$ 1,59) | 0,46 | 0,09 | Cửa hàng tiêu chuẩn, ít tham gia Promo2 |
| Cụm 3 | 8.873 | 674,55 ($\pm$ 240,59) | 10,27 ($\pm$ 2,30) | 0,46 | 1,00 | Cửa hàng khu dân cư có giỏ hàng gia đình cao nhất chuỗi |

---

## Phát hiện 2: Đối sánh 54 kịch bản hồi quy và hiện tượng trôi dạt thời gian

Thực nghiệm đầy đủ 54 kịch bản (3 tỷ lệ chia × 3 không gian 24D, PCA 7D, LDA 6D × 6 mô hình) cho thấy ưu thế tuyệt đối của các mô hình phi tuyến và vai trò bổ trợ rõ rệt của giảm chiều dữ liệu:

| Mô hình | Không gian | Tỷ lệ 4:1 RMSPE | Tỷ lệ 4:1 $R^2$ | Tỷ lệ 7:3 RMSPE | Tỷ lệ 7:3 $R^2$ | Tỷ lệ 6:4 RMSPE | Tỷ lệ 6:4 $R^2$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Random Forest | Gốc 24D | 0,1043 | 0,9635 | 0,1136 | 0,9599 | 0,1907 | 0,9299 |
| Random Forest | PCA 7D | 0,1085 | 0,9585 | 0,1193 | 0,9550 | 0,2037 | 0,9219 |
| K-NN ($K = 15$) | LDA 6D | 0,1082 | 0,9554 | 0,1474 | 0,9312 | 0,2051 | 0,9127 |
| MLP ($L_2$ + dừng sớm) | PCA 7D | 0,1119 | 0,9556 | 0,1241 | 0,9458 | 0,2411 | 0,9151 |
| K-NN ($K = 15$) | Gốc 24D | 0,1378 | 0,9407 | 0,1609 | 0,9063 | 0,2259 | 0,9179 |
| MLP ($L_2$ + dừng sớm) | Gốc 24D | 0,1414 | 0,9302 | 0,1532 | 0,9059 | 0,2252 | 0,9070 |
| Lasso ($L_1$) | Gốc 24D | 0,1969 | 0,5035 | 0,1943 | 0,6196 | 0,3518 | 0,4657 |
| Linear Regression | Gốc 24D | 0,1987 | 0,4758 | 0,1939 | 0,6160 | 0,4910 | 0,0474 |

<p align="center">
  <img width="48%" src="./figures/nb03_02_mlp_loss_and_rf_importance.png" alt="Kiểm soát quá khớp MLP và độ quan trọng đặc trưng Random Forest">
  <img width="48%" src="./figures/nb03_03_residual_analysis.png" alt="Phân tích phần dư giữa các mô hình hồi quy">
  <br><i>Hình 4: Hiệu quả điều chuẩn trên MLP, mức độ quan trọng đặc trưng ở Random Forest và chẩn đoán phần dư.</i>
</p>

Ba kết luận kỹ thuật nổi bật:
1. Mô hình phi tuyến vượt xa tuyến tính: Random Forest trên 24D dẫn đầu ổn định trên cả 3 tỷ lệ chia (RMSPE 0,1043, MAE chỉ 62,79 khách/ngày ở tỷ lệ 4:1) nhờ nắm bắt tốt tương tác giữa lịch sử khách, khuyến mãi và thứ trong tuần.
2. Giảm chiều nâng cấp rõ rệt K-NN và MLP: chiếu sang LDA 6D giúp K-NN giảm RMSPE từ 0,1378 xuống 0,1082; chiếu sang PCA 7D giúp MLP giảm từ 0,1414 xuống 0,1119 và triệt tiêu sạch tương quan phần dư theo quy mô cửa hàng ($|r| \le 0,012$), trong khi mô hình tuyến tính Ridge để sót tương quan dương rất lớn ($r \approx +0,48\text{–}0,50$).
3. Cảnh báo trôi dạt thời gian ở tỷ lệ 6:4: khi mốc cắt rơi vào 11/12/2014, biến `Year` trên tập Train trở thành hằng số 2014 khiến OLS tụt $R^2$ xuống 0,0474 và MLP trên LDA 6D bị ngoại suy bùng nổ; ngược lại PCA 7D (đã chủ động loại `Year`) giữ vững $R^2 = 0,9151$ trên MLP và Random Forest bất biến ở mức $R^2 = 0,9299$.

---

## Phát hiện 3: Phân loại 3 mức ca trực và tác động trực giao hóa của PCA

Khi rời rạc hóa lượng khách thành 3 mức ca trực cân bằng (Ca 0 $\le 613$, Ca 1 từ 614 đến 861, Ca 2 $> 861$ khách), việc so sánh giữa dữ liệu gốc 24D, PCA 7D và LDA 2D cho thấy hai kết quả rất đáng chú ý:

| Mô hình | Không gian | Tỷ lệ 4:1 Accuracy | Tỷ lệ 4:1 Macro-F1 | Tỷ lệ 4:1 Log-Loss | Tỷ lệ 7:3 Accuracy | Tỷ lệ 7:3 Log-Loss |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| SoftMax Regression | Gốc 24D | 0,8419 | 0,8446 | 0,3842 | 0,8134 | 0,4324 |
| SoftMax Regression | PCA 7D | 0,8393 | 0,8420 | 0,3808 | 0,8256 | 0,4041 |
| SoftMax Regression | LDA 2D | 0,7730 | 0,7767 | 0,5027 | 0,7517 | 0,5537 |
| Hybrid Naive Bayes | Gốc 24D | 0,7558 | 0,7583 | 0,8120 | 0,7464 | 0,8767 |
| Gaussian Naive Bayes | PCA 7D | 0,7417 | 0,7429 | 0,6072 | 0,7344 | 0,6318 |
| Gaussian Naive Bayes | Gốc 24D | 0,7224 | 0,7210 | 1,4120 | 0,7128 | 1,5001 |

<p align="center">
  <img width="48%" src="./figures/nb04_01_pca_impact_accuracy_logloss.png" alt="Tác động của PCA lên Accuracy và Log-Loss">
  <img width="48%" src="./figures/nb04_02_confusion_matrices.png" alt="Ma trận nhầm lẫn phân loại 3 mức ca trực">
  <br><i>Hình 5: Tác động trực giao hóa của PCA lên độ chính xác, Log-Loss và ma trận nhầm lẫn trên 7.662 mẫu kiểm định.</i>
</p>

- Phép chiếu PCA 7D loại bỏ tương quan lặp giữa các biến trễ `Lag_14`, `Lag_21`, `Lag_28` và `Store_Train_Mean`, giúp GaussianNB vừa tăng Accuracy (72,24% lên 74,17%) vừa cắt giảm tới 57% Log-Loss (1,412 xuống 0,607).
- SoftMax trên 24D và PCA 7D đạt xấp xỉ 84% độ chính xác (riêng tỷ lệ 7:3 bản PCA 7D còn vượt bản 24D: 82,56% so với 81,34%), và chỉ có 4 trên 7.662 mẫu kiểm định (0,05%) bị nhầm cách 2 bậc giữa Ca 0 và Ca 2.

---

## Phát hiện 4: Đánh giá lịch trực nhân sự 14 ngày trên toàn chuỗi 80 cửa hàng

Từ dự báo của mô hình tốt nhất Random Forest 24D quy đổi với định mức $M = 50$ lượt khách/nhân viên/ngày cho 14 ngày cuối cùng (18/07 – 31/07/2015), kết quả trên 2 cửa hàng mẫu (cửa hàng 87 loại a và cửa hàng 335 loại b) cùng toàn chuỗi 80 cửa hàng (964 ngày mở cửa thực tế) đạt độ sát thực tế rất cao:

<p align="center">
  <img width="48%" src="./figures/nb04_03_staffing_schedule_14days.png" alt="Lịch trực 14 ngày minh họa tại cửa hàng 87 và 335">
  <img width="48%" src="./figures/nb05_01_all80_staffing_evaluation.png" alt="Đánh giá sai lệch lịch trực trên toàn chuỗi 80 cửa hàng">
  <br><i>Hình 6: Minh họa lịch trực 14 ngày tại cửa hàng 87, 335 và phân bố sai lệch nhân sự trên toàn hệ thống 80 cửa hàng.</i>
</p>

| Nhóm cửa hàng | Số cửa hàng | Số ngày mở | Khớp đúng 0 NV | Lệch $\le 1$ NV | Lệch $\le 2$ NV | Tổng công đề xuất | Tổng công thực tế |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| StoreType a | 44 | 528 | 28,41% | 67,42% | 85,61% | 9.195 | 8.999 |
| StoreType b | 2 | 28 | 7,14% | 14,29% | 32,14% | 1.195 | 1.164 |
| StoreType c | 11 | 132 | 28,03% | 66,67% | 86,36% | 2.221 | 2.215 |
| StoreType d | 23 | 276 | 34,42% | 84,78% | 96,38% | 3.680 | 3.608 |
| Toàn hệ thống | 80 | 964 | 29,46% | 70,75% | 87,24% | 16.291 | 15.986 |

- 70,75% số ngày mở cửa có sai lệch tối đa 1 nhân viên và 87,24% lệch tối đa 2 nhân viên.
- Tổng số lượt công đề xuất toàn chuỗi trong 2 tuần là 16.291 lượt so với 15.986 lượt thực tế (chênh chỉ +1,91%), tạo biên dự phòng vừa đủ hạn chế tình trạng thiếu người ở giờ cao điểm mà không đội chi phí lương.
- Riêng nhóm ngoại ô `StoreType d` đạt độ chính xác vượt trội (84,78% lệch tối đa 1 nhân viên và 96,38% lệch tối đa 2 nhân viên), trong khi 2 siêu cửa hàng `StoreType b` có dao động lớn hơn do đón lượng khách rất lớn và nhạy với sự kiện cục bộ.

---

## Đề xuất tối ưu hóa vận hành chuỗi cửa hàng

1. Thiết lập định mức phục vụ riêng theo từng cụm hành vi cửa hàng: tách định mức $M$ cho Cụm 0 (siêu cửa hàng trung tâm giỏ nhỏ 6,68 EUR, giao dịch nhanh) khác với Cụm 3 (cửa hàng khu dân cư giỏ gia đình 10,27 EUR, thời gian thanh toán lâu hơn) thay vì áp một mức cố định 50 khách/nhân viên cho toàn chuỗi.
2. Triển khai mô hình kép trong lập lịch 14 ngày: sử dụng Random Forest 24D để tính số lượng nhân sự chi tiết từng ngày, kết hợp bộ phân loại SoftMax (trên PCA 7D gọn nhẹ) làm lớp cảnh báo nhanh 3 mức ca trực cho quản lý cửa hàng.
3. Chống trôi dạt mô hình khi vận hành dài hạn: loại bỏ các biến xu hướng tuyến tính cứng như `Year` khỏi không gian giảm chiều, ưu tiên tái huấn luyện theo cửa sổ trượt định kỳ và bổ sung dữ liệu ngoại sinh (thời tiết, sự kiện địa phương) riêng cho nhóm siêu cửa hàng loại b.
4. Áp dụng hàm mất mát bất đối xứng theo chi phí ca trực: ở các phiên bản mở rộng tiếp theo (XGBoost hoặc LightGBM), phạt nặng hơn sai số dự báo thiếu nhân sự vào ngày Thứ Hai khởi động khuyến mãi và mùa cao điểm tháng 12 để bảo vệ trải nghiệm khách hàng.
