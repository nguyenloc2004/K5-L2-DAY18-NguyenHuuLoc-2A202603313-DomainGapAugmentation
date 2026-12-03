# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603313
Link fork GitHub: https://github.com/nguyenloc2004/K5-L2-DAY18-NguyenHuuLoc-2A202603313-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

| Tập | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|
| test_real (24 ảnh) | 138 | 4 | 1 | 1 |
| real_train (30 ảnh) | 172 | 2 | 5 | 3 |

Trên tập test_real, em đã sửa các ảnh r018, r026, r028, r032 và r034: thêm một box bị sót ở r026, xóa một box thừa ở r032 và chỉnh lại các box chưa ôm sát vật. Trên real_train, ảnh r058 được thêm 3 box bị sót, r067 và r077 mỗi ảnh xóa một box gán thừa, còn r053 cũng được sửa lại. Hai lỗi gặp nhiều nhất là sót các vật nhỏ ở xa và gán thừa box person cho người đang ngồi trên xe. Trường hợp khó quyết định là người đi xe máy: người và xe chồng lên nhau gần như hoàn toàn, nên khó chọn giữa giữ cả hai box hay chỉ giữ box xe.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.3

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 60.9 | 60.7 | 61.0 | 96.3 |
| synth_only | 33.2 | 37.7 | 28.7 | 95.5 |

Mô hình synth_only đạt 95.5 AP50 trên ảnh mô phỏng nhưng chỉ còn 33.2 trên ảnh thật, tức chênh 62.3 điểm, và lớp person (28.7) còn giảm nặng hơn lớp car (37.7). Trong `results/synth_only_misses.jpg`, ở ảnh r026 (ô trên trái) mô hình bỏ sót gần hết xe, kể cả chiếc xe trắng lớn ngay phía trước. Một khác biệt rõ là ảnh mô phỏng lặp lại gần như cùng một khung cảnh (xe buýt trắng trên cùng một con phố), còn ảnh thật nhìn từ trong xe nên có kính lái, nắp capo và nhiều xe nhỏ ở xa. Recall chỉ 24.5 trong khi precision là 83.3 cho thấy mô hình ít đoán sai nhưng bỏ sót rất nhiều vật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

| Lượt | Thay đổi so với lượt trước | Synth | AP50 thật | car | person | So với real_only |
|---|---|---:|---:|---:|---:|---:|
| thu1 | Thêm 200 ảnh synthetic (không lọc) | 200 | 59.8 | 69.9 | 49.7 | −1.1 |
| thu2 | Giảm synthetic còn 100 | 100 | 61.9 | 64.8 | 59.0 | +1.0 |
| thu3 | Thêm `fliplr: 0.5` (đơn giản) | 100 | 63.1 | 66.0 | 60.2 | +2.2 |
| thu4 | Thêm `mosaic: 1.0` (nâng cao) | 100 | 67.7 | 66.9 | 68.5 | +6.8 |

Ở thu1, em giả thuyết rằng thêm 200 ảnh mô phỏng sẽ giúp mô hình thấy nhiều vật hơn; car tăng lên 69.9 nhưng person tụt mạnh còn 49.7 nên AP50 thật thấp hơn real_only, vì vậy lượt sau giảm lượng synthetic. Ở thu2, giảm còn 100 ảnh để dữ liệu thật không bị lấn át, AP50 thật lên 61.9 và person hồi về 59.0, nên giữ 100 ảnh và thử thêm lật ngang. Ở thu3, `fliplr: 0.5` chỉ giúp AP50 tăng nhẹ lên 63.1, nên em chuyển sang một augmentation mạnh hơn là mosaic. Ở thu4, `mosaic: 1.0` cho kết quả tốt nhất với AP50 thật 67.7 và person tăng lên 68.5, nên được chọn làm cấu hình cuối. Em không lọc ảnh mô phỏng mà chỉ thay đổi số lượng dùng (200 ảnh ở thu1, 100 ảnh từ thu2 đến thu4). Trong `results/thu4_batch.jpg`, mosaic ghép nhiều mảnh ảnh vào một khung nên một số vật bị cắt ở mép, nhưng box vẫn được cắt theo và khớp với phần vật còn lại.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 60.9 | 60.7 | 61.0 | 56.6 | 72.3 | 96.3 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 33.2 | 37.7 | 28.7 | 24.5 | 83.3 | 95.5 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 67.7 | 66.9 | 68.5 | 53.1 | 80.9 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 63.1 | 66.0 | 60.2 | 53.1 | 79.2 | 98.1 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 61.9 | 64.8 | 59.0 | 55.2 | 76.7 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 59.8 | 69.9 | 49.7 | 53.1 | 78.4 | 99.8 |

Cấu hình đã chọn: thu4

Cấu hình được chọn là thu4 (30 ảnh thật và 100 ảnh mô phỏng, có `fliplr: 0.5` và `mosaic: 1.0`), đạt AP50 thật 67.7, cao hơn real_only 6.8 điểm. Tuy vậy recall của thu4 (53.1) vẫn thấp hơn real_only (56.6), trong khi precision tăng từ 72.3 lên 80.9, nên phần điểm tăng chủ yếu đến từ việc đoán chính xác hơn chứ chưa phải tìm được nhiều vật hơn. Giới hạn lớn nhất là tập test chỉ có 24 ảnh và cấu hình lại được chọn trên chính tập này, mỗi lượt cũng chỉ chạy một seed, nên mức tăng có thể một phần do may mắn và chưa chắc lặp lại trên dữ liệu mới.
