Network Intrusion & Cyber Attack Detection
Task: Preprocess network traffic data (encode protocols, normalize packet stats); combine clustering (DBSCAN/K-Means) and distance metrics (Mahalanobis/Euclidean) to isolate anomalous connections; compare unsupervised anomaly detection against supervised models; evaluate detection capability on novel attack signatures.
Dataset: [Kaggle - NSL-KDD Dataset](https://www.kaggle.com/datasets/hassan06/nslkdd)

## Checklist trong notebook

- [x] **01 — Dùng chung:** encode, chuẩn hóa; tách fit/tune/calibration, giữ test riêng.
- [x] **02–04 — Hướng không giám sát:** thử nhiều k, eps, min_samples; Euclidean và
  Mahalanobis khi gom cụm/chấm điểm; bỏ covariance local không phù hợp và giải thích ngay trong notebook.
- [x] **05 — Hướng giám sát:** thử LR/RF/XGBoost với nhiều tham số, chọn bằng tune.
- [x] **06 — So sánh và tấn công mới:** cùng target FPR, known/novel, từng họ/signature và số mẫu.

Chạy **01 → 02 → 03 → 04** cho hướng 1; **01 → 05** cho hướng 2; cuối cùng **06**.
Code và lý do lựa chọn nằm trực tiếp trong notebook. Hướng 1 học Normal-only, có dùng nhãn để lọc Normal.
