# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (COCO). Mỗi vòng train từ cùng weight với 50 epoch, ảnh 640 px, batch 8 và `freeze=23`.
- **Bộ test** gồm 30 ảnh từ ba đoạn ghi, có 93 box `car`, 7 `truck` và 12 `pedestrian`. Dùng cùng bộ test đã chốt cho cả bốn lần đo.
- **Cách chọn 20 ảnh vòng 0** Dùng `al.py init --seed 42` để rải ảnh qua 7 đoạn ghi và giữ khoảng cách ít nhất 3 giây giữa hai ảnh cùng đoạn. Lô đầu có nhiều cảnh và ít ảnh sát nhau.
- **Quy ước tự thêm khi gán nhãn** N/A. Khi nhập nhãn CVAT, áp dụng ngưỡng chiều cao 16 px trên ảnh gốc 480 × 300 theo [guideline](docs/GUIDELINE.md#2-cách-vẽ-box).
- **Nguồn nhãn train** Vòng 0 dùng bản nháp có hỗ trợ AI đã được người học rà trong CVAT. Hai vòng sau dùng danh sách và nhãn gợi ý mới do model chọn. Nhãn đã rà được dùng lại theo đúng tên ảnh. Người học rà bổ sung 3 ảnh vòng 1 ở job #52 và 6 ảnh vòng 2 ở job #53. Tập train cuối có 50 ảnh, với 143 box `car`, 10 `truck` và 12 `pedestrian`.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.682 | 0.847 | 0.741 | 0.790 | 0.827 | 0.465 | 0.754 |
| round0 | 20 | 0.746 | 0.906 | 0.777 | 0.837 | 0.903 | 0.682 | 0.654 |
| round1 | 35 | 0.790 | 0.897 | 0.777 | 0.833 | 0.891 | 0.716 | 0.762 |
| round2 | 50 | 0.782 | 0.854 | 0.786 | 0.819 | 0.890 | 0.670 | 0.786 |

AP50 đo theo ngưỡng IoU 0,50. mAP50 là trung bình AP50 của ba lớp. Precision, Recall và F1 dùng ngưỡng confidence 0,25.

## 3. Từng vòng active learning

| Vòng | Ảnh đã duyệt / ảnh model chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | Ảnh bất định tiêu biểu |
|---|---:|---|---|
| round1 | 15 / 15 | 20 / 38 / 1 / 12 / 12 | `d19_029.jpg`, điểm 0,9094. Xe bị che một phần và có rơ-moóc trong khung hình, nên khó tách phần xe nhìn thấy. |
| round2 | 15 / 15 | 17 / 22 / 1 / 3 / 4 | `d19_129.jpg`, điểm 0,6907. Nhiều xe đỗ sát nhau trong vùng tối, nên mép từng xe khó thấy. |

Các số box lấy từ `labels/roundN.edits.json`, sau khi so nhãn đã rà với pre-label của lần train lại. Lô vòng 1 có 71 box và lô vòng 2 có 43 box sau khi áp dụng ngưỡng 16 px.

## 4. Phân tích

- **So với baseline COCO.** mAP50 tăng từ 0,682 lên 0,746 ở vòng 0 và đạt 0,790 ở vòng 1. Vòng 2 đạt 0,782. So với baseline, AP50 vòng 2 của `car` tăng từ 0,827 lên 0,890, `truck` tăng từ 0,465 lên 0,670 và `pedestrian` tăng từ 0,754 lên 0,786.
- **Biến động theo lớp.** `truck` cải thiện nhiều nhất so với baseline và vẫn có AP50 thấp nhất ở vòng cuối. Từ vòng 1 sang vòng 2, AP50 của `truck` giảm từ 0,716 xuống 0,670, còn `pedestrian` tăng từ 0,762 lên 0,786. Bộ test chỉ có 7 box `truck`, nên vài ca khó có thể làm điểm lớp này biến động đáng kể.
- **Bỏ sót ở `d19_214.jpg`.** Nhãn test có một người cao 18 px. CSV vòng 2 không có dự đoán `pedestrian` từ confidence 0,25 trên ảnh này. Kích thước nhỏ có thể khiến model khó nhận ra dáng người.
- **Nhận nhầm ở `d19_253.jpg`.** Model dự đoán `pedestrian` ở mép phải với confidence 0,652, trùng vị trí người đang đạp xe. Model có thể nhận ra thân người khi phần xe đạp bị cắt ở mép ảnh.
- **Ảnh được chọn qua các vòng.** Vòng 0 rải ảnh theo đoạn ghi. Hai vòng sau ưu tiên các cảnh model dự đoán kém chắc chắn, như `d19_029.jpg` có nhiều xe che nhau và `d19_129.jpg` có dãy xe đỗ trong vùng tối.

## 5. Giới hạn

- Bộ test có 30 ảnh từ ba đoạn ghi, với 7 box `truck` và 12 box `pedestrian`. Một vài ca bỏ sót có thể làm AP của các lớp này dao động rõ. Cần thêm đoạn ghi độc lập để kiểm tra xu hướng ở cảnh mới.
- Quy trình dừng sau vòng 2 theo phạm vi bắt buộc của lab. Nếu có thêm hai giờ, có thể rà tiếp lô vòng 3 và so với một lô lấy ngẫu nhiên cùng số ảnh để kiểm tra tác dụng của việc chọn ảnh theo độ bất định.
