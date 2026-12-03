# Lời thuyết trình theo từng slide

Bản tiếng Việt để đọc thử, bám theo **15 slide chính và 3 slide phụ lục** trong `bao-cao-de-14-en.pptx`.

Các đoạn văn là lời nói gợi ý. *Phần in nghiêng là hướng dẫn chỉ hình, không cần đọc thành tiếng.*

---

## Slide 1 — Giới thiệu đề tài

Em xin trình bày đề tài 14: Phát hiện xâm nhập và tấn công mạng trên bộ dữ liệu NSL-KDD.

Hướng tiếp cận chính của bài là học các đặc điểm của kết nối mạng bình thường, sau đó đo mức độ sai lệch của từng kết nối để phát hiện những trường hợp đáng nghi.

Phần trình bày hiện tại đi từ dữ liệu, tiền xử lý và phân cụm đến tính điểm dị biệt, chọn ngưỡng và đánh giá kết quả phát hiện.

## Slide 2 — Bài toán và hướng tiếp cận

Bài toán được xem xét theo hướng **phát hiện dị biệt**, hay anomaly detection. Một kết nối được xem là đáng nghi khi hành vi của nó lệch đáng kể so với những hành vi bình thường đã học.

Trong đó, phân cụm giúp mô tả các nhóm hành vi tương đồng. Độ đo khoảng cách giúp lượng hóa mức độ sai lệch của một kết nối so với các nhóm hoặc phân phối bình thường.

Các mô hình phân lớp có giám sát sẽ đóng vai trò đối chiếu. Mục tiêu cuối cùng của đề tài còn bao gồm đánh giá khả năng phát hiện những kiểu tấn công chưa xuất hiện trong dữ liệu huấn luyện.

Cần phân biệt rằng **một điểm có hành vi bất thường chưa chắc là một cuộc tấn công**. Vì vậy, sau khi phát hiện, em cần đối chiếu với nhãn thật để đánh giá mức độ chính xác.

## Slide 3 — Cấu trúc dữ liệu NSL-KDD

Trong NSL-KDD, mỗi dòng biểu diễn một kết nối mạng. Dữ liệu gốc có **43 cột**, gồm 41 đặc trưng, một cột nhãn và một cột độ khó mẫu.

Trong 41 đặc trưng, có ba đặc trưng phân loại là `protocol_type`, `service` và `flag`. Ba đặc trưng này mô tả giao thức, dịch vụ và trạng thái của kết nối.

38 đặc trưng còn lại được lưu dưới dạng số, bao gồm các biến đếm, tỷ lệ và cờ nhị phân. Ví dụ như thời lượng kết nối, số byte gửi và nhận, hoặc số lần đăng nhập thất bại.

Cột `label` cho biết kết nối là bình thường hay thuộc một kiểu tấn công. Cột `difficulty` là thông tin bổ sung về độ khó mẫu và không được đưa vào đầu vào của mô hình.

*Chỉ vào bảng dữ liệu phía dưới: đây là ba dòng đầu của dữ liệu thật, đã thêm tên cột và chỉ trích một số cột để dễ quan sát. Không cần đọc toàn bộ danh sách đặc trưng.*

## Slide 4 — Tổng quan quy trình

Slide này tóm tắt những phần em đã thực hiện. Đầu tiên, em chuẩn bị dữ liệu NSL-KDD: mã hóa biến phân loại, chuẩn hóa và chia dữ liệu để học, chọn cấu hình và đánh giá.

Sau đó, em triển khai hai hướng. Hướng không giám sát học hành vi Normal bằng K-Means và DBSCAN, kết hợp khoảng cách Euclidean và Mahalanobis để chấm điểm bất thường. Em thử nhiều cấu hình, kiểm tra chất lượng cụm và đặt ngưỡng cảnh báo.

Hướng có giám sát học từ cả Normal và Attack. Em thử Logistic Regression, Random Forest và XGBoost, sau đó chọn tham số trên dữ liệu tune.

Hai hướng được so sánh trên cùng tập test. Em quan tâm đồng thời khả năng phát hiện và mức báo nhầm. Cuối cùng, em tách các tấn công đã biết và tấn công mới để đánh giá theo từng họ và từng tên. Những slide tiếp theo tập trung vào lý do lựa chọn và kết quả của từng phần.

*Chỉ ô dữ liệu, hai nhánh, rồi hai ô so sánh và đánh giá novel.*

## Slide 5 — Xử lý đặc trưng và lý do lựa chọn

### Cốt lõi cần nhớ

- Bỏ `label` khỏi đầu vào để không đưa đáp án cho mô hình; `difficulty` là thông tin phụ; `num_outbound_cmds` là cột hằng.
- Categorical chỉ one-hot, không log hay StandardScaler. Ví dụ `[icmp, tcp, udp]`, TCP là `[0, 1, 0]`.
- Với một số biến đếm/byte/thời lượng: `log1p` rồi StandardScaler. Các biến số còn lại chỉ StandardScaler.
- Ví dụ trên slide lấy bốn bản ghi Normal fit có src_bytes bằng 0, 233, 2.249 và 89.581.520; bảng in giá trị raw, log1p và z sau scaler.
- StandardScaler dùng μ và σ học từ fit; one-hot vẫn là 0/1. Category mới cho toàn 0 ở nhóm đó, không thêm cột từ test.

### Lời nói gợi ý

Ở phần tiền xử lý, em chia đầu vào thành từng nhóm vì mỗi nhóm cần một cách biến đổi khác nhau.

Trước hết, label được giữ làm đáp án để đánh giá. Difficulty là thông tin phụ, không phải đặc trưng traffic dùng để dự đoán. Num_outbound_cmds là cột hằng nên không giúp phân biệt các kết nối. Ba cột này không nằm trong đầu vào.

Với protocol_type, service và flag, em dùng one-hot thay vì gán số có thứ tự. Ví dụ theo thứ tự icmp, tcp, udp, TCP được biểu diễn là 0, 1, 0. Khi gặp category mới, encoder giữ nguyên số cột và cho nhóm tương ứng bằng 0.

Bảng số lấy bốn dòng Normal thật trong tập fit, với src_bytes lần lượt là 0, 233, 2,249 và 89,581,520. Đây là các dòng đại diện mức nhỏ nhất, trung vị, gần p95 và lớn nhất. Các dòng đều có nhãn Normal và chỉ minh họa phép biến đổi. Sau log1p, các giá trị tương ứng là 0.000, 5.455, 7.719 và 18.311. Z âm chỉ cho biết giá trị nhỏ hơn trung bình fit, không phải một khoảng cách âm. Log làm giảm ảnh hưởng của độ lớn, không xóa các dòng có giá trị lớn.

Sau đó, StandardScaler đưa các biến số về thang đo theo trung bình và độ lệch chuẩn của dữ liệu fit. Các biến số còn lại không log mà chỉ chuẩn hóa. Các cột one-hot vẫn giữ dạng 0 hoặc 1. Toàn bộ thống kê và danh mục đều học từ fit, sau đó dùng lại cho dữ liệu chưa thấy.

## Slide 6 — Chia dữ liệu và số chiều đầu vào

### Cốt lõi cần nhớ

| Tập | Số dòng | Vai trò |
|---|---|---|
| Fit | 75.583 | Học transform/mô hình; nhánh một lớp chỉ dùng Normal |
| Tune | 25.195 | Chọn tham số supervised bằng AP |
| Calibration | 25.195 | Dùng 13.469 Normal để chọn ngưỡng |
| Official test | 22.544 | Đánh giá cuối trên cùng các dòng test |

- Encoder/scaler một lớp fit trên 40.405 Normal; nhánh giám sát fit trên 75.583 dòng có nhãn.
- `76 = 37 + 3 + 26 + 10`; `118 = 37 + 3 + 67 + 11`. Số cột categorical thay đổi theo danh mục được thấy trong từng tập fit.
- Encoder/scaler không học lại thống kê hoặc danh mục từ tune/calibration/test. Tune có nhãn chỉ chọn tham số supervised; calibration đặt ngưỡng.
- Hai nhánh khác biểu diễn và dữ liệu được phép thấy, nên kết luận là so sánh hai pipeline.

### Lời nói gợi ý

Để tách việc học và đánh giá, em giữ nguyên official test gồm 22.544 dòng. Official train được chia 60 phần trăm cho fit, 20 phần trăm cho tune và 20 phần trăm cho calibration.

Fit dùng để học encoder, scaler và mô hình. Tune có nhãn được dùng để chọn tham số của các mô hình giám sát bằng Average Precision. Calibration chỉ lấy các dòng Normal, gồm 13.469 mẫu trong lần chia này, để chọn ngưỡng cảnh báo. Sau khi các lựa chọn đã cố định, em mới đánh giá trên test.

Hai hướng dùng cùng công thức biến đổi nhưng học encoder riêng trên các tập được phép thấy. Nhánh phát hiện dị biệt fit transform trên 40.405 dòng Normal. Nhánh giám sát fit trên toàn bộ 75.583 dòng fit có nhãn.

Đó là lý do số cột khác nhau. Cả hai có 37 biến số và 3 loại giao thức. Nhánh Normal chỉ quan sát được 26 dịch vụ và 10 flag, nên có 76 cột. Nhánh giám sát quan sát được 67 dịch vụ và 11 flag, nên có 118 cột. Đây là số cột của lần chạy hiện tại. Vì hai hướng có biểu diễn khác nhau, kết quả sau này là so sánh hai pipeline chứ không chỉ riêng thuật toán.

## Slide 7 — 1. Unsupervised: Core Ideas

Nhánh này học từ các kết nối Normal, không dùng nhãn Attack để fit cụm. Có nhãn Normal để lọc dữ liệu tham chiếu nên chính xác hơn có thể gọi là phát hiện dị biệt một lớp. K-Means đại diện mỗi nhóm bằng tâm. DBSCAN dùng vùng đủ mật độ và giữ các điểm lõi. Với điểm mới, notebook tự tính khoảng cách tới lõi; DBSCAN không cung cấp predict như K-Means.
Biểu đồ là số lượng thật trong mẫu 3.000 Normal. K-Means k=4 có một cụm chỉ 7 điểm. DBSCAN m=100, q85 có 221 điểm noise nhưng đây vẫn là Normal ít phổ biến, không tự động coi là Attack. Cỡ cụm vì vậy cần xem cùng silhouette.
Euclidean đo độ xa trực tiếp. Mahalanobis xét độ phân tán và tương quan. Bản global dùng một covariance cho Normal; bản local cần đủ mẫu trong từng cụm. Những slide tiếp theo sẽ thử từng workflow, giữ riêng lựa chọn trên fit và kết quả trên test.

## Slide 8 — 1. K-Means + Euclidean

Workflow bắt đầu từ 3.000 Normal đã tiền xử lý, giảm còn 20 chiều. Em thử năm giá trị k, sau đó lấy khoảng cách tới tâm gần nhất làm score. Ngưỡng là p95 của score trên 13.469 Normal calibration. Score vượt ngưỡng được gắn cảnh báo; nhãn test chỉ được dùng sau đó để tính chỉ số.
Dấu sao là lựa chọn bằng hình học trên fit: k=2 có silhouette 0,916. Tuy nhiên cụm nhỏ nhất chỉ có 7 mẫu và phần lớn điểm dồn về cụm còn lại. Điều này giải thích vì sao chỉ nhìn silhouette chưa đủ để chọn một bộ phát hiện tốt.
Khi khảo sát k=20, F1 test đạt 83,17% so với 74,86% ở k=2; nhưng có cụm chỉ một điểm. Đây là phân tích độ nhạy trên test, không được gọi k=20 là cấu hình tối ưu đã chọn. Bảng so sánh cuối vẫn dùng quy tắc chọn trước test. Kết quả ở slide này cố định seed 36; phần so sánh chính lấy trung bình hai seed.

## Slide 9 — 1. DBSCAN + Euclidean

DBSCAN không cần đặt số cụm. Em thay min_samples bằng 10, 30 và 100. Với mỗi mức, eps lấy từ ba phân vị 85%, 95%, 99% của khoảng cách lân cận trên Normal fit. Như vậy eps được xác định theo dữ liệu, không đặt một giá trị tùy ý cho mọi không gian.
Hai heatmap là F1 và FPR test thực tế của chín cấu hình. Ô viền là cấu hình được chọn theo silhouette trừ tỷ lệ noise trên fit. Ở seed 36, PCA20, đó là m=30, q95, eps khoảng 5,35. Mô hình tạo hai cụm và 87 điểm noise, recall test 76,11%, FPR 4,13%.
Để chấm điểm test, em lấy khoảng cách đến core gần nhất rồi chia eps, thay vì coi nhãn noise khi fit là dự đoán cho test. Các cấu hình q99 có F1 test cao hơn nhưng không được chọn bằng nhãn test. Bảng nhỏ cho thấy khi cùng q95, thay min_samples vẫn làm số cụm, noise và kết quả thay đổi rõ rệt.

## Slide 10 — 1. Mahalanobis: Global and Local

Có hai cách dùng Mahalanobis. Global whitening dùng một covariance LedoitWolf học từ Normal, đổi hệ tọa độ rồi chạy K-Means hoặc DBSCAN bằng Euclidean. Khi quy về hệ tọa độ trước whitening, đây là hình học Mahalanobis global. Ký hiệu W chỉ cách biến đổi này.
Local Mahalanobis dùng covariance riêng trong từng cụm đã tạo. Chỉ 13 trên 112 ứng viên qua gate: silhouette ít nhất 0,05, tất cả cụm đủ mẫu và covariance ổn định. Có 75 ứng viên bị loại do cụm nhỏ, 24 do không đủ phân tách. Không cố tính một covariance kém tin cậy để đủ bảng.
Bảng ghép cặp cùng cấu hình, chỉ đổi scorer. Với DB-E m100/q85, recall trung bình tăng từ 57,90% lên 69,09%, FPR giảm từ 2,57% xuống 2,23%; nhưng AP giảm nhẹ. KM-W k2 tăng recall trung bình nhưng hai seed còn chênh rõ, thể hiện bằng nét liền và nét đứt. Vì vậy không kết luận Mahalanobis luôn tốt hơn. Gate đếm toàn lưới PCA10/20; số trong bảng cố định PCA20.

## Slide 11 — 2. Supervised: Model Families

Ở hướng giám sát, dữ liệu fit có cả Normal và Attack. LR là đường cơ sở tuyến tính. Random Forest kết hợp nhiều cây học tương đối độc lập. XGBoost thêm cây theo từng bước để sửa lỗi còn lại. Cả ba dự đoán nhị phân Normal hoặc Attack, không học riêng 17 tên tấn công mới.
Em thử C bằng 0,1, 1 và 10 cho LR; hai độ sâu cho RF và XGBoost. RF và XGBoost đều dùng 200 cây. Bảy cấu hình chạy với hai seed tạo 14 lần fit. Mỗi họ được chọn riêng theo Average Precision trên tune có nhãn, trước khi xem test.
Biểu đồ là AP tune thật, trục đã phóng lớn để thấy chênh lệch rất nhỏ. Dấu sao tương ứng LR C10, RF không giới hạn độ sâu và XGB depth6. AP tune gần 1 không đồng nghĩa AP test cũng gần 1; test có những dạng tấn công và phân bố khác. Bảng phụ lục giữ toàn bộ 14 kết quả để đối chiếu.

## Slide 12 — 2. Supervised: Threshold Experiments

Sau khi chọn mô hình theo tune, em chưa dùng nhãn test để đặt ngưỡng. Em so sánh ngưỡng xác suất mặc định 0,5 với p95 của score Attack trên 13.469 Normal calibration. Cả hai đều dùng cùng mô hình đã fit; chỉ thay điểm vận hành.
Với RF, ngưỡng 0,5 cho recall 60,88% và FPR 2,68%. Dùng p95 calibration, recall tăng lên 97,93% nhưng FPR test cũng tăng thành 13,42%. XGBoost có đánh đổi tương tự, dù mức tăng khác. Vì vậy chỉ báo cáo recall cao sẽ bỏ qua chi phí báo động nhầm.
Mốc 5% là mục tiêu trên Normal calibration, không phải ràng buộc chắc chắn trên Normal test. Hai tập có phân bố khác nhau nên tỷ lệ vượt ngưỡng thay đổi. Những slide so sánh tiếp theo dùng cùng quy tắc calibration p95 để đối chiếu các pipeline, đồng thời luôn ghi FPR test thực tế. Số là trung bình hai seed, không phải kết quả của một lần chạy thuận lợi nhất.

## Slide 13 — 3. Comparison on the Same Test Set

Bảng so sánh bảy nhóm pipeline trên cùng official test. KM-E là K-Means Euclidean; DB-E là DBSCAN Euclidean; DB-W là DBSCAN sau global whitening. G-Mah là Mahalanobis global không phân cụm. Ba nhóm còn lại là LR, RF, XGB.
Nhánh không giám sát chọn cấu hình theo chất lượng hình học fit trong từng không gian và seed. Nhánh giám sát chọn theo AP tune. Tất cả dùng p95 trên Normal calibration, sau đó mới tính test. Hai hướng được phép thấy dữ liệu khác nhau và có 76 so với 118 đặc trưng trước PCA, nên đây là so sánh pipeline hoàn chỉnh.
RF đạt recall và F1 cao nhất trong bảng nhưng FPR cũng cao nhất. DB-W tăng recall so với DB-E với một mức tăng báo nhầm. XGB có AP test cao nhất nhưng AP không phải recall tại một ngưỡng cụ thể. KM-E biến động khá lớn giữa hai seed. Thanh sai số biểu diễn khoảng min-max của hai lần chạy, không phải khoảng tin cậy thống kê. Không có một mô hình thắng mọi tiêu chí.

## Slide 14 — 3. Known and Novel Attacks

Novel được định nghĩa theo tên tấn công: không xuất hiện trong official train, nhưng có trong test. Test có 3.750 bản ghi thuộc 17 tên như vậy, còn 9.083 bản ghi Attack thuộc tên đã thấy. Em tách theo tên trước rồi mới nhóm họ; một họ xuất hiện trong train vẫn có thể chứa tên tấn công mới trong test.
Bảng màu dùng recall thực, màu đậm nghĩa là bắt được tỷ lệ cao hơn. RF có novel micro recall 94,76%; DB-W 76,65%; XGB 83,87%. Tuy nhiên hàng R2L cho thấy sự khác biệt lớn: DB-W chỉ 16%, XGB 25,9%, RF 75,7%. Nếu chỉ báo cáo micro tổng, nhóm DoS và Probe đông mẫu sẽ che phần yếu này.
Macro là trung bình recall của 17 tên, mỗi tên một trọng số. Nó giúp thấy độ phủ giữa các dạng tấn công. U2R chỉ có 30 mẫu nên kết quả cần đọc cùng support. Recall cao của RF vẫn đi kèm FPR 13,42%. Không thể diễn giải bảng này là bằng chứng phát hiện tốt mọi cuộc tấn công mới trong thực tế.

## Slide 15 — 3. Findings and Operating Choice

Kết luận của em là lựa chọn theo chi phí vận hành. Trong ba ứng viên này, nếu cần ít báo nhầm hơn thì DB-W là một lựa chọn: FPR 4,68%, novel recall 76,65%. Nếu ưu tiên bắt tấn công mới và chấp nhận kiểm tra nhiều cảnh báo hơn thì RF đạt 94,76% novel recall, đổi lại FPR 13,42%. XGB nằm giữa hai điểm này ở cả hai chỉ số; điều đó không tự chứng minh nó là lựa chọn tốt nhất.
Biểu đồ đổi tỷ lệ thành số bản ghi thật để dễ hình dung. Trên 9.711 Normal test, RF báo nhầm trung bình 1.303 bản ghi, DB-W 454,5 và XGB 861. Trên 3.750 novel, số bị bỏ sót tương ứng là 196,5; 875,5; và 605. Số lẻ là trung bình của hai lần chạy, không phải nửa bản ghi trong một lần dự đoán.
Giới hạn là phân cụm chỉ dùng 3.000 Normal mỗi seed, thử hai seed và một cách chia dữ liệu. Một số tên novel có hai mẫu. Bước tiếp theo hợp lý là kiểm tra thêm mẫu và chia thời gian, đồng thời xác định mức báo động mà người vận hành chấp nhận được. Phần trình bày chính kết thúc ở đây.

## Slide 16 — Appendix A: Unsupervised Search

Phụ lục này giữ độ phủ thí nghiệm. Hai seed, hai số chiều PCA và hai không gian cho 40 fit K-Means cùng 72 fit DBSCAN, tổng 112 fit phân cụm. Mỗi fit có thể chấm Euclidean và thử local Mahalanobis. Cộng bốn global reference thành 228 ứng viên score; 129 hợp lệ và 99 bỏ qua.
Nhánh local của K-Means qua gate 5 trên 40, DBSCAN 8 trên 72. Lý do bỏ qua chủ yếu là cụm quá nhỏ, không phải lỗi chương trình. Biểu đồ dùng cấu hình được chọn riêng trong mỗi không gian; nó cho thấy PCA và seed đều có thể làm thay đổi recall. Đây là kiểm tra độ nhạy giới hạn, không thay thế nhiều lần chia dữ liệu độc lập.

## Slide 17 — Appendix B: All Novel Attack Signatures

Đây là toàn bộ 17 tên tấn công mới và recall của bảy pipeline. Support nằm ngay cạnh từng tên. Mục đích là tránh để một recall tổng đẹp che mất từng điểm mù.
RF vẫn yếu ở snmpgetattack, recall khoảng 9,8% trên 178 mẫu. DB-W và XGB cũng có những hàng rất thấp ở nhóm R2L. Những tên như worm có hai mẫu nên một sai khác rất nhỏ về số bản ghi có thể đổi recall rất mạnh. Khi bị hỏi mô hình có bắt được tấn công mới hay không, câu trả lời cần nêu cả định nghĩa mới, support và tên cụ thể; không chỉ nêu micro recall.

## Slide 18 — Appendix C: Supervised Search Results

Bảng giữ đủ 14 cấu hình theo từng seed để truy lại lựa chọn. Cột Selected chỉ phụ thuộc Tune AP trong từng họ và seed. AP test có thể giảm dù AP tune tăng, như LR C10 so với C0,1; điều đó không làm thay đổi lựa chọn đã cố định trước test. RF và XGBoost dùng 200 cây. XGBoost có learning_rate 0,1 và subsample 0,9. Bảng này là phụ lục trả lời câu hỏi tham số, không cần đọc từng dòng trong bài 15 phút.
