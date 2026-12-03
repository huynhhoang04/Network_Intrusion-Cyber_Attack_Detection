# Lời thuyết trình - 17 slide, giới hạn 15 phút

Bản slide tiếng Anh. Lời nói tiếng Việt cũng có trong Speaker Notes. Mốc diễn tập: 14:40, chỉ còn 20 giây đệm. Với 17 slide, giới hạn 15 phút rất sát: cần lướt slide mở đầu, workflow tổng quan, điểm mù và kết luận. Nếu nói một phút cho mọi slide thì sẽ vượt 15 phút. Không đọc lần lượt tất cả các hàng hoặc tên đặc trưng.

| Slide | Thời lượng | Mốc kết thúc |
|---|---:|---:|
| 1. Network Intrusion & Cyber Attack Detection | 20 giây | 0:20 |
| 2. Problem and Approach | 60 giây | 1:20 |
| 3. NSL-KDD Dataset Structure | 60 giây | 2:20 |
| 4. Data Split and Class Distribution | 60 giây | 3:20 |
| 5. Feature Preprocessing: Actual Before / After | 60 giây | 4:20 |
| 6. Workflow Overview | 20 giây | 4:40 |
| 7. 1. Unsupervised Workflow and Search | 60 giây | 5:40 |
| 8. 1. Cluster Diagnostics from Actual Fits | 60 giây | 6:40 |
| 9. 1. Unsupervised: From Clusters to Scores | 60 giây | 7:40 |
| 10. 1. Unsupervised: Best TEST Result per Scorer | 60 giây | 8:40 |
| 11. 2. Supervised Workflow and Model Search | 60 giây | 9:40 |
| 12. 2. Thresholds Change the Operating Point | 60 giây | 10:40 |
| 13. 2. Supervised: Top Five TEST Results | 60 giây | 11:40 |
| 14. 3. Comparison: More Detection, More False Alarms | 60 giây | 12:40 |
| 15. 3. Detection of Unseen Attack Names | 60 giây | 13:40 |
| 16. 3. Blind Spots Remain Visible by Attack Name | 30 giây | 14:10 |
| 17. Conclusion: Recall Improves at a Measurable Cost | 30 giây | 14:40 |

Mốc ưu tiên: kết thúc slide 6 khoảng 4:40, slide 10 khoảng 8:40, slide 13 khoảng 11:40. Giữ thời gian cho so sánh và tấn công mới. Nếu chậm, ở slide 8 chỉ nói k=2 và trường hợp DBSCAN một cụm, slide 10/13 chỉ nói hàng đứng đầu, slide 16 chỉ nói hai hàng SNMP.

## Slide 1 - Network Intrusion & Cyber Attack Detection

Em trình bày bài toán phát hiện tấn công trên NSL-KDD theo hai hướng: không giám sát và giám sát. Bài báo cáo tập trung vào cách thiết kế thí nghiệm, kết quả phát hiện và khả năng nhận diện những tên tấn công chưa có trong tập train.

## Slide 2 - Problem and Approach

Yêu cầu của đề tài là xử lý dữ liệu kết nối mạng, kết hợp phân cụm với khoảng cách để phát hiện dị biệt, rồi so với các mô hình giám sát và kiểm tra Attack mới. Em dùng hành vi Normal làm tham chiếu cho hướng không giám sát. Khoảng cách tới tham chiếu tạo score, còn ngưỡng chuyển score thành Normal hoặc Attack. Các mô hình giám sát học trực tiếp từ nhãn để tạo một hướng đối chiếu. Kết quả được xem bằng recall, precision, F1 và ROC-AUC, kèm số báo nhầm và bỏ sót. Mục tiêu ưu tiên recall nhưng vẫn giữ precision và F1 ở mức chấp nhận được.

## Slide 3 - NSL-KDD Dataset Structure

Mỗi dòng NSL-KDD biểu diễn một kết nối mạng. Có 41 đặc trưng, thêm nhãn và difficulty nên tổng cộng 43 cột. Ba biến phân loại là protocol_type, service và flag. Ba biến này không đưa trực tiếp dạng chữ vào mô hình mà sẽ được one-hot. 38 cột số gồm thời lượng, số byte, chỉ báo nhị phân, số lần kết nối và các tỷ lệ lỗi ở mức kết nối hoặc host. Label chứa normal hoặc tên tấn công, sau đó quy về Normal và Attack để học và đánh giá. Difficulty không phải thông tin traffic đầu vào. Bảng dưới là ba dòng thật của train. Dữ liệu đầu vào này cũng không chứa địa chỉ IP gốc.

## Slide 4 - Data Split and Class Distribution

Official train có 125.973 dòng, chia 60% fit, 20% tune và 20% calibration, giữ tỷ lệ Normal và Attack. Hướng không giám sát có 40.405 Normal fit để học biến đổi và lấy mẫu phân cụm. Hướng giám sát dùng toàn bộ 75.583 dòng fit có nhãn. Calibration ở cả hai hướng chỉ dùng 13.469 Normal để đặt ngưỡng. Tune tính AP và đánh dấu đại diện cho giám sát, nhưng không lọc các cấu hình ở bước đánh giá hiện tại. Bảng dưới cho thấy dữ liệu lệch lớp mạnh: U2R chỉ có 52 dòng train. Vì vậy kết quả tổng thể cần đi cùng phân tích theo từng tên tấn công.

## Slide 5 - Feature Preprocessing: Actual Before / After

Ba biến categorical được one-hot. Ví dụ protocol có icmp, tcp và udp thì mỗi giá trị thành một hàng chỉ báo như bảng trái. Phần số loại num_outbound_cmds vì là hằng số, còn 37 cột. Trong đó 12 cột được log1p rồi chuẩn hóa, 25 cột còn lại chỉ chuẩn hóa. Bảng src_bytes dùng bốn mẫu thật và thống kê học từ Normal fit: gần 90 triệu byte giảm còn z khoảng 7,05 sau hai bước. Bảng phải giải thích số chiều: cùng 37 biến số, nhưng service và flag có số giá trị đã gặp khác nhau giữa Normal fit và labeled fit, nên tổng là 76 và 118. Category chưa gặp được mã hóa thành khối toàn số không, không sinh cột mới.

## Slide 6 - Workflow Overview

Sơ đồ này nối các bước vừa trình bày. Sau tiền xử lý, dữ liệu đi theo hai hướng. Mỗi hướng tạo score và lấy Normal calibration để đặt ngưỡng. Cuối cùng, cả hai dự đoán trên cùng test để so sánh tổng thể và kiểm tra các tên tấn công mới. Hai phần tiếp theo đi chi tiết vào cách thực hiện từng hướng.

## Slide 7 - 1. Unsupervised Workflow and Search

Mỗi seed lấy 3.000 mẫu từ 40.405 Normal fit. PCA học trên chính mẫu đó, chiếu xuống 10 hoặc 20 chiều, rồi áp dụng cùng phép biến đổi cho calibration và test. 10D giữ khoảng 72-75% phương sai, còn 20D giữ khoảng 93%. Em thử PCA nguyên và PCA cộng global whitening. Hai seed tạo hai mẫu gốc và tám ma trận đầu vào. K-Means thử 13 giá trị k, tổng cộng 104 mô hình. DBSCAN thử ba mức min_samples và ba phân vị để suy ra eps, tổng cộng 72 mô hình. Các nhánh dùng cùng mẫu trong một seed, nên sự khác nhau đến từ biến đổi hoặc tham số. Đây là lưới khám phá, chưa bảo đảm tìm được tham số tối ưu.

## Slide 8 - 1. Cluster Diagnostics from Actual Fits

Trước khi xem phát hiện Attack, em kiểm tra các cụm học được trên Normal. Ở K-Means, k bằng 2 có silhouette rất cao, khoảng 0,916, nhưng thực chất chia thành 2.993 và 7 mẫu. Vì thế silhouette cao không đồng nghĩa cụm cân đối hay phát hiện Attack tốt. Biểu đồ dưới là số mẫu từng cụm của k bằng 4. Bên phải giữ DBSCAN min_samples bằng 30 và tăng phân vị suy ra eps. Noise giảm từ 208 xuống 16 mẫu, nhưng cấu hình cuối chỉ còn một cụm, nên silhouette không xác định. Bảng và hình này cho thấy vì sao cần xem cỡ cụm, noise và kết quả phát hiện, thay vì chọn tham số bằng một chỉ số duy nhất.

## Slide 9 - 1. Unsupervised: From Clusters to Scores

Từ các cụm đã fit, K-Means Euclidean lấy khoảng cách tới tâm gần nhất. DBSCAN lấy khoảng cách tới core point gần nhất rồi chia eps. Local Mahalanobis học trung bình và covariance riêng từng cụm, sau đó lấy khoảng cách nhỏ nhất qua các cụm. Cấu hình này phải qua điều kiện độ tách cụm, số mẫu và covariance ổn định, nên chỉ có 14 trường hợp hợp lệ. Global Mahalanobis là baseline không phân cụm, dùng một trung bình và covariance cho toàn bộ mẫu Normal sau PCA, có bốn trường hợp. Mỗi scorer dùng đúng phép biến đổi đã học rồi tạo hai vector: 13.469 score calibration và 22.544 score test. Tổng cộng lưu 194 bộ score hợp lệ.

## Slide 10 - 1. Unsupervised: Best TEST Result per Scorer

Bảng lấy kết quả có recall cao nhất trong từng nhóm score, sau điều kiện precision ít nhất 90% và F1 ít nhất 80%. Các dòng này đều dùng phân vị calibration 90%. DBSCAN Euclidean đạt recall 89,46%, precision 92,05% và bỏ sót 1.353 mẫu. K-Means Euclidean đạt recall 86,03%, nhưng chỉ có 663 cảnh báo nhầm. Các nhóm local Mahalanobis và global có recall thấp hơn tại kết quả đứng đầu tương ứng. Đây là các cấu hình khác nhau, nên bảng mô tả kết quả tốt nhất đã quan sát, không phải chỉ thay một thành phần để chứng minh nguyên nhân. Em giữ DBSCAN Euclidean cho phần so sánh cuối.

## Slide 11 - 2. Supervised Workflow and Model Search

Hướng giám sát học trên đủ 75.583 dòng fit, gồm Normal và Attack, với 118 đặc trưng và không qua PCA. Logistic Regression học ranh giới tuyến tính. Random Forest gộp nhiều cây, còn XGBoost thêm cây để sửa lỗi dần. Lưới thử gồm ba mức C cho Logistic Regression, hai mức độ sâu cho mỗi nhóm cây và hai seed, tổng cộng 14 mô hình. Cả Random Forest và XGBoost dùng 200 cây. Sau fit, mỗi mô hình tạo score trên calibration và test. Tune tính AP và đánh dấu sáu đại diện, nhưng bước sau vẫn đánh giá cả 14. Vì thế AP tune hiện là thông tin đối chiếu, chưa quyết định mô hình cuối cùng đem so sánh.

## Slide 12 - 2. Thresholds Change the Operating Point

Cả hai hướng đều lấy score trên 13.469 Normal calibration và chọn phân vị 99, 95 hoặc 90%. Score cao hơn ngưỡng thì dự đoán Attack, thấp hơn hoặc bằng thì Normal. Phân vị là cách chọn ngưỡng, còn số score cắt thực tế khác nhau giữa các mô hình. Ví dụ cùng Random Forest seed 36, cutoff mặc định 0,5 cho recall 60,57%. Phân vị calibration 95% cho cutoff 0,015, recall tăng thành 98,08%, nhưng FP tăng từ 262 lên 1.253. FPR test ở điểm đó là 12,90%. Do phân bố khác nhau, mục tiêu 5% trên calibration không bảo đảm 5% trên test.

## Slide 13 - 2. Supervised: Top Five TEST Results

Đây là top năm cấu hình giám sát trên test, sau điều kiện precision và F1. Hai vị trí đầu là Random Forest không giới hạn độ sâu. Seed 36 đạt recall 98,08%, precision 90,95% và F1 94,38%, bỏ sót 247 mẫu. Các cấu hình XGBoost có recall thấp hơn nhưng ROC-AUC cao hơn, vì AUC đánh giá chất lượng xếp hạng qua nhiều ngưỡng, còn recall ở đây gắn với đúng điểm hoạt động đã chọn. Logistic Regression không vào bảng do F1 tốt nhất trong các điểm đã thử vẫn dưới 80%. Bảng này xét cả 14 mô hình, không chỉ các đại diện được đánh dấu bằng AP tune.

## Slide 14 - 3. Comparison: More Detection, More False Alarms

Hai nhánh dùng cùng test nhưng giữ cấu hình và ngưỡng đứng đầu riêng: DBSCAN ở phân vị 90%, Random Forest ở 95%. Random Forest tăng recall từ 89,46% lên 98,08%, trong khi precision giảm từ 92,05% xuống 90,95%. Theo số mẫu, nó bỏ sót ít hơn 1.106 Attack và báo nhầm thêm 262 Normal. Với ưu tiên giảm bỏ sót, đây là đánh đổi phù hợp hơn trong phạm vi kết quả báo cáo. Tuy nhiên thứ hạng đã xem trên test và hai điểm khác cả seed lẫn ngưỡng. Vì vậy em kết luận theo hai điểm hoạt động cụ thể này, chưa suy rộng thành ưu thế tuyệt đối của thuật toán.

## Slide 15 - 3. Detection of Unseen Attack Names

Tấn công mới ở đây là tên có trong test nhưng không xuất hiện trong official train. Có 3.750 mẫu thuộc 17 tên như vậy. Giữ nguyên hai cấu hình và ngưỡng trước, DBSCAN phát hiện 82,69% mẫu mới, Random Forest đạt 95,09%. Random Forest bắt 3.566 mẫu và bỏ sót 184. Nhưng macro recall, tức cho mỗi tên trọng số bằng nhau, chỉ đạt 88,51%. Điều đó cho thấy một số tên vẫn rất khó, dù tỷ lệ tính trên toàn bộ mẫu cao. Đây là kiểm tra các tên vắng trong train của NSL-KDD, chưa phải bằng chứng phát hiện mọi tấn công zero-day ngoài thực tế.

## Slide 16 - 3. Blind Spots Remain Visible by Attack Name

Hai hàng SNMP cho thấy kết quả tổng thể có thể che điểm mù. Với snmpgetattack, cả hai chỉ đạt khoảng 4,5% và 8,4% recall. Nhưng với snmpguess, DBSCAN đạt 1,8%, còn Random Forest đạt 100%. Vì thế cần xem theo từng tên, không kết luận chung cho mọi tấn công SNMP. Cơ chế gây nhầm cần phân tích tiếp từ đặc trưng và mẫu bỏ sót.

## Slide 17 - Conclusion: Recall Improves at a Measurable Cost

Tóm lại, tại các điểm báo cáo, Random Forest phù hợp hơn khi ưu tiên recall: 98,08% tổng thể và 95,09% với các tên Attack mới. Đổi lại, DBSCAN có ít cảnh báo nhầm hơn. Giới hạn chính là chỉ lấy 3.000 Normal mỗi seed để phân cụm, lưới tham số thủ công và xếp hạng tốt nhất sau khi đã xem test. Bước tiếp theo là đánh giá độc lập và phân tích nhóm tấn công bị bỏ sót.
