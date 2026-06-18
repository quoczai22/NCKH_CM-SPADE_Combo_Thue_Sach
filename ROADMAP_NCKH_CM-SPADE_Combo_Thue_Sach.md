# Roadmap NCKH

# Đề tài
**Nghiên cứu và cải tiến CM-SPADE kết hợp Pipeline tiền xử lý dữ liệu nhằm nâng cao hiệu quả khai phá mẫu tuần tự trong bài toán sinh Combo thuê sách**

## Mục tiêu giai đoạn 1
**Thời gian:** 19/06/2026 → 01/07/2026

Mục tiêu là xây dựng một Prototype (MVP) khoảng 70–80% chức năng để:
- Chạy xuyên suốt pipeline.
- CM-SPADE hoạt động ổn định.
- Sinh Sequential Pattern.
- Đề xuất Combo thuê sách ở mức cơ bản.
- Demo cho giảng viên và nhóm nghiên cứu để nhận góp ý.

## Kiến trúc tổng thể

```text
Raw Rental Data
    ↓
Data Cleaning
    ↓
AI Classification
    ↓
Feature Reduction
    ↓
Outlier Detection
    ↓
Sliding Window
    ↓
KMeans + Silhouette Score
    ↓
Dynamic MinSup
    ↓
CM-SPADE / CM-SPADE+
    ↓
Sequential Pattern
    ↓
Combo Recommendation
```

## Tiến độ

### 19/06
- Thiết kế Pipeline
- Thiết kế Dataset
- Thiết kế Sequence Database

### 20/06 – 22/06
- Data Cleaning
- AI hỗ trợ phân loại sách
- Feature Reduction
- Outlier Detection

### 23/06
- Sliding Window
- Chuẩn hóa Sequence Database

### 24/06
- KMeans
- Chọn K bằng Silhouette Score

### 25/06 – 27/06
- Triển khai CM-SPADE / CM-SPADE+
- Dynamic MinSup
- Sinh Sequential Pattern

### 28/06
- Sinh Combo Recommendation Prototype

### 29/06
- Benchmark
- So sánh SPADE / CM-SPADE / CM-SPADE+

### 30/06
- Refactor
- README
- Demo Dataset

### 01/07
- Demo với giảng viên và nhóm
- Thu thập Feedback
- Lập danh sách cải tiến Phase 2

## Các thành phần cần hoàn thành

- AI Classification
- Feature Reduction
- Outlier Detection
- Sliding Window
- KMeans
- Silhouette Score
- Dynamic MinSup
- CM-SPADE
- Combo Recommendation

## Chưa thực hiện ở Phase 1

- Dashboard
- Website Production
- API
- Parallel Mining
- Incremental Mining
- Decision Engine
- Tối ưu hiệu năng cuối cùng

## Tiêu chí hoàn thành

- Pipeline chạy xuyên suốt.
- Dữ liệu ổn định.
- CM-SPADE hoạt động.
- Sinh được Pattern.
- Sinh được Combo.
- Demo được.
- Sẵn sàng nhận phản biện và cải tiến.
