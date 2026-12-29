# Dự báo lượng khách hàng theo ngày tại chuỗi cửa hàng Rossmann để hỗ trợ tối ưu hóa lịch trực nhân sự

Sử dụng dữ liệu giao dịch hàng ngày của chuỗi bán lẻ dược mỹ phẩm Rossmann, repository này xây dựng quy trình học máy từ khâu làm sạch chống rò rỉ dữ liệu thời gian, khám phá đặc trưng, giảm chiều, phân cụm hành vi cửa hàng, thực nghiệm 54 kịch bản hồi quy, phân loại 3 mức ca trực cho tới quy đổi thành bảng lịch trực nhân sự trước 14 ngày trên toàn hệ thống 80 cửa hàng mẫu.

Quá trình thực hiện bao gồm các giai đoạn chính dưới đây, người đọc có thể truy cập trực tiếp bằng cách nhấn vào từng bước:

1. [Hiểu bài toán kinh tế và vận hành](#bài-toán-kinh-tế-và-vận-hành)
2. [Dữ liệu, xử lý Bavaria Gap và thiết kế 24 đặc trưng](./data/README.md)
3. [Hệ thống 5 notebook thực nghiệm từ EDA đến xếp lịch trực](./notebooks/README.md)
4. [Phân tích kết quả, kể chuyện qua dữ liệu và đề xuất vận hành](./reports/README.md)
5. [Báo cáo tiểu luận PDF](./reports/NguyenVanBinh_32_report.pdf) và [Slide thuyết trình PDF](./reports/NguyenVanBinh_32_slides.pdf)

Trong file `README.md` gốc này sẽ trình bày bối cảnh vận hành, mục tiêu nghiên cứu, tóm tắt kết quả nổi bật, hướng dẫn chạy lại toàn bộ thực nghiệm và lời kết.

## Danh mục nội dung
- [Bài toán kinh tế và vận hành](#bài-toán-kinh-tế-và-vận-hành)
- [Mục tiêu phân tích](#mục-tiêu-phân-tích)
- [Tóm tắt kết quả nổi bật](#tóm-tắt-kết-quả-nổi-bật)
- [Giải thích cấu trúc repo và hướng dẫn chạy](#giải-thích-cấu-trúc-repo-và-hướng-dẫn-chạy)
- [Lời kết](#lời-kết)

## Bài toán kinh tế và vận hành

### Vì sao cần dự báo lượng khách hàng thay vì chỉ dự báo doanh thu?
Tại các chuỗi bán lẻ quy mô lớn như Rossmann với hơn 3.000 siêu thị tại 7 quốc gia châu Âu, khối lượng công việc trực tiếp của thu ngân, tư vấn viên và nhân viên bổ sung quầy kệ phụ thuộc chặt chẽ vào số lượt khách ghé thăm mỗi ngày (`Customers`) hơn là tổng doanh thu (`Sales`).

Trên thực tế, hai cửa hàng có cùng mức doanh thu ngày vẫn có nhu cầu nhân sự hoàn toàn khác nhau do chênh lệch cấu trúc giỏ hàng. Một siêu cửa hàng tại nhà ga đón khoảng 2.000 lượt khách với giỏ hàng trung bình khoảng 6,5 EUR đòi hỏi số lượng quầy thu ngân gấp gần 3 lần so với một cửa hàng khu dân cư ngoại ô chỉ đón khoảng 700 lượt khách nhưng giỏ hàng vượt 10 EUR.

### Thách thức khi lập lịch trực nhân sự truyền thống
- Ràng buộc pháp lý về thời hạn công bố lịch: theo quy định lao động, bảng phân ca thường phải được chốt và thông báo cho nhân viên trước tối thiểu 14 ngày ($H = 14$), đòi hỏi mô hình chỉ được sử dụng dữ liệu trễ an toàn từ 14 ngày trở về trước.
- Chi phí sai số hai chiều: dự báo thiếu nhân sự gây ùn tắc quầy thanh toán, làm khách bỏ giỏ hàng và giảm trải nghiệm; ngược lại dự báo thừa gây lãng phí trực tiếp quỹ lương vận hành.

## Mục tiêu phân tích
1. Xây dựng quy trình tiền xử lý chống rò rỉ dữ liệu thời gian chặt chẽ: loại bỏ 180 cửa hàng bị đứt chuỗi Bavaria Gap, lấy mẫu phân tầng 80 cửa hàng (38.306 bản ghi mở cửa sạch), thiết kế 24 đặc trưng đầu vào và kiểm chứng trên 3 tỷ lệ chia tăng dần theo thời gian (4:1, 7:3 và 6:4).
2. Phân tích cấu trúc dữ liệu không giám sát và có giám sát: đối sánh PCA 7 chiều (chọn lọc từ 12 đặc trưng lõi giữ trên 94,8% phương sai) với LDA, đồng thời phân cụm hành vi cửa hàng bằng K-Means và GMM để nhận diện rõ sự khác biệt giỏ hàng giữa các nhóm siêu thị.
3. Thực nghiệm toàn diện 54 kịch bản hồi quy (3 tỷ lệ chia × 3 không gian 24D, PCA 7D, LDA 6D × 6 họ mô hình OLS, Ridge, Lasso, K-NN, MLP và Random Forest) kèm phân tích tương quan phần dư và phát hiện hiện tượng trôi dạt thời gian ở tỷ lệ 6:4.
4. Phân loại 3 mức ca trực cân bằng (so sánh GaussianNB, HybridNB và SoftMax Regression) và quy đổi dự báo hồi quy sang bảng lịch trực nhân sự 14 ngày thực tế trên toàn chuỗi 80 cửa hàng.

## Tóm tắt kết quả nổi bật

| Hạng mục | Kết quả chính | Ý nghĩa vận hành |
| :--- | :--- | :--- |
| Dự báo lượt khách tốt nhất (tỷ lệ 4:1) | Random Forest (24D) đạt Val RMSPE = 0,1043, MAE = 62,79 khách/ngày, $R^2 = 0,9635$ | Bám sát diễn biến ngày thường, cuối tuần và cao điểm khuyến mãi |
| Vai trò của giảm chiều (tỷ lệ 4:1) | K-NN trên LDA 6D hạ RMSPE từ 0,1378 xuống 0,1082; MLP trên PCA 7D hạ từ 0,1414 xuống 0,1119 ($R^2 = 0,9556$) | Giảm chiều gọn sạch giúp mô hình khoảng cách và mạng nơ-ron chống quá khớp và triệt tiêu sai số hệ thống |
| Phân cụm hành vi cửa hàng (K = 4) | Cụm 0 (siêu cửa hàng trung tâm) đón 1.976 khách/ngày nhưng giỏ chỉ 6,68 EUR; Cụm 3 (khu dân cư Promo2) đón 675 khách/ngày nhưng giỏ tới 10,27 EUR | Cơ sở tách riêng định mức nhân sự giữa nhóm ưu tiên quầy thu ngân nhanh và nhóm giỏ hàng gia đình |
| Phân loại 3 mức ca trực (tỷ lệ 4:1) | SoftMax đạt Accuracy 84,19% (24D) và 83,93% (PCA 7D), chỉ 0,05% mẫu nhầm cách 2 bậc; PCA 7D giảm 57% Log-Loss cho GaussianNB | Giảm thiểu gần như tuyệt đối rủi ro xếp nhầm giữa ca thấp điểm và ca cao điểm |
| Xếp lịch trực 14 ngày toàn chuỗi 80 cửa hàng | 70,75% ngày mở cửa lệch tối đa 1 nhân viên; 87,24% lệch tối đa 2 nhân viên; riêng nhóm ngoại ô loại d đạt 84,78% ($\le 1$ nhân viên) và 96,38% ($\le 2$ nhân viên) | Tổng công đề xuất 16.291 lượt so với 15.986 thực tế (chỉ +1,91%), đảm bảo biên an toàn vận hành |

## Giải thích cấu trúc repo và hướng dẫn chạy

### Cấu trúc thư mục
Mỗi thư mục đều có file `README.md` riêng hướng dẫn chi tiết nội dung bên trong:
- [`data/`](./data/README.md): Chứa `data_nguon/store.csv`, toàn bộ 6 tệp dữ liệu đã chia theo 3 tỷ lệ thời gian (`train/` và `test/`) cùng tệp dự báo tốt nhất `best_val_predictions_4_1.csv`. File thô `train.csv` gốc (36 MB) được hướng dẫn tải trực tiếp từ Kaggle nếu cần chạy lại từ bước 0.
- [`notebooks/`](./notebooks/README.md): Chứa 5 notebook thực nghiệm đánh số từ `01` đến `05` cho toàn bộ quy trình từ làm sạch đến xếp lịch 80 cửa hàng.
- [`reports/`](./reports/README.md): Trình bày đầy đủ câu chuyện dữ liệu kèm 16 biểu đồ PNG (`figures/`), 13 bảng kết quả CSV (`tables/`), báo cáo tiểu luận 50+ trang (`NguyenVanBinh_32_report.pdf`) và slide thuyết trình (`NguyenVanBinh_32_slides.pdf`).

### Hướng dẫn chạy lại thực nghiệm
Cài đặt các thư viện cần thiết:
```bash
pip install -r requirements.txt
```

Chạy lần lượt các notebook từ `01` đến `05` trong thư mục `notebooks/` (các tập `data/train/` và `data/test/` đã được chuẩn bị sẵn nên có thể chạy trực tiếp từ notebook `02` đến `05`, hoặc tải thêm `train.csv` từ Kaggle Rossmann Store Sales đặt vào `data/data_nguon/` để chạy từ notebook `01`).

### Công nghệ sử dụng
- Python 3.12+, Jupyter Notebook
- NumPy, Pandas, SciPy, Scikit-learn
- Matplotlib, Seaborn

## Lời kết
Dự án này là bài tập lớn học phần Học máy (MAT3533) do em cùng nhóm sinh viên Khoa Toán – Cơ – Tin học, Trường Đại học Khoa học Tự nhiên – ĐHQGHN thực hiện dưới sự hướng dẫn của thầy Cao Văn Chung.

Quá trình thực hiện giúp em nắm vững tư duy thiết kế pipeline học máy cho dữ liệu chuỗi thời gian bán lẻ: từ kiểm soát chặt rò rỉ dữ liệu, chọn lọc đặc trưng giảm chiều, chẩn đoán phần dư và trôi dạt thời gian cho tới việc quy đổi đầu ra mô hình thành lịch trực nhân sự có thể áp dụng ngay trong vận hành.

Em xin cảm ơn anh chị và các bạn đã dành thời gian theo dõi dự án.

Thông tin liên hệ:
- Tác giả: Nguyễn Văn Bình (cùng thành viên nhóm thực hiện: Nguyễn Anh Đức, Vũ Khắc Huy Vinh)
- Email: binhnguyenvan422@gmail.com
- GitHub: [https://github.com/EnbacMig21](https://github.com/EnbacMig21)
