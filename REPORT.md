# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`; các vòng dùng cùng cấu hình 50 epoch, ảnh 640 px và `freeze=23`.
- **Bộ test:** 30 ảnh, gồm 77 `car`, 9 `truck` và 10 `pedestrian` (96 box).
- **Cách chọn 20 ảnh vòng 0:** dùng `py tools/al.py init --seed 42`. Danh sách được rải qua các đoạn ghi để có nhiều khung cảnh hơn và tránh chỉ lấy các khung hình sát nhau.
- **Quy ước tự thêm:** Không có; áp dụng guideline của lab.

## 2. Kết quả từng phase

Số liệu được tạo bởi `py tools/al.py summary` và đo trên cùng bộ test:

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.730 | 0.816 | 0.833 | 0.825 | 0.904 | 0.468 | 0.819 |
| round0 | 20 | 0.689 | 0.826 | 0.792 | 0.809 | 0.927 | 0.492 | 0.647 |
| round1 | 35 | 0.727 | 0.827 | 0.844 | 0.835 | 0.930 | 0.361 | 0.891 |
| round2 | 50 | 0.773 | 0.812 | 0.854 | 0.832 | 0.936 | 0.437 | 0.945 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 57 / 3 / 0 / 7 / 6 | `d19_060.jpg`: uncertainty 0.9054; cảnh giao thông đông, xe lớn tối ở giữa ảnh và có che khuất, khiến hình dáng/lớp khó phân biệt. |
| round2 | 15/15 | 42 / 1 / 2 / 7 / 4 | `d19_093.jpg`: uncertainty 0.7768; có nhiều xe ở các khoảng cách khác nhau và xe buýt không thuộc lớp cần gán, dễ gây nhầm khi dự đoán. |

## 4. Phân tích

Round0 giảm mAP50 từ 0.730 xuống 0.689; round1 phục hồi lên 0.727 và round2 đạt 0.773, cao hơn baseline 0.043. Từ baseline đến round2, AP50 của `car` tăng 0.032 (0.904 lên 0.936), `pedestrian` tăng 0.127 (0.819 lên 0.945), còn `truck` giảm 0.031 (0.468 xuống 0.437). `pedestrian` cải thiện nhiều nhất; `truck` vẫn là lớp khó nhất theo AP50.

- **Ví dụ bỏ sót (FN):** `d19_042.jpg` có nhãn chuẩn `car` và `pedestrian` nhưng không có dự đoán cùng lớp đạt IoU 0.50. Các vật thể nhỏ và ở xa có thể là nguyên nhân. Trên toàn bộ test round2 có FN ở cả ba lớp: car 5, truck 4, pedestrian 5; vì vậy không ghi N/A cho FN.
- **Ví dụ nhận nhầm (FP):** `d19_184.jpg` là pickup được gán `car`, nhưng model đồng thời dự đoán `truck` gần như trùng box `car`; hình dáng pickup có thể khiến model nhầm lớp. Ở `d19_024.jpg`, model còn tạo hai box `truck` chồng lặp trên cùng vùng, một dấu hiệu dự đoán trùng.
- **Ảnh được chọn:** round0 dùng danh sách seed 42 rải qua các đoạn ghi; round1 và round2 ưu tiên ảnh có uncertainty cao, như các cảnh đông xe/che khuất ở `d19_060.jpg` và `d19_093.jpg`. Active learning tập trung vào ảnh model phân vân thay vì chỉ lấy mẫu theo seed.

## 5. Giới hạn

Bộ test chỉ có 30 ảnh từ ba đoạn ghi, nên kết quả có thể phụ thuộc vào bối cảnh cụ thể và không đại diện cho mọi tình huống giao thông. Số box `truck` (9) và `pedestrian` (10) ít hơn `car` (77), làm AP theo lớp nhạy với một vài dự đoán hoặc box chưa khớp. mAP tăng không đồng nghĩa mọi lớp đều cải thiện; AP50 của `truck` ở round2 vẫn thấp hơn baseline.

Tôi dừng sau round2 vì đã hoàn thành hai vòng active learning được chấm điểm; round3 là tùy chọn. Nếu có thêm hai giờ, tôi sẽ làm round3 và tập trung rà các trường hợp xe pickup dễ nhầm `car`/`truck`, đồng thời giữ nguyên bộ test để so sánh.
