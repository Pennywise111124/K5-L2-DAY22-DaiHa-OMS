# Báo cáo cá nhân Day 22 OMS — Đỗ Thị Huyền (04048)

## Phần việc phụ trách

- Cài repo, môi trường Python và gói ảnh ca chiều; tạo task CVAT OMS (task 23, 20 ảnh, 4 job) và Pose (task 25, 8 ảnh, 2 job).
- Nạp bản nháp do AI tạo, sửa tay nhãn OMS 20 ảnh và pose 8 ảnh, export bản before và after.
- Ghi review log, điền phiếu QC, chạy checker và nộp bài.

## Đóng góp và kiểm chéo

- Soát toàn bộ 20 ảnh so với guideline, gồm các ảnh tối wb01, wb02, wb10, wb18.
- Đối chiếu lượt 2 của Nguyễn Văn Đại với bản before; chấp nhận sửa `belt` ở wb13, wb15 thành `unknown`, giữ `occluded=0` ở các box bị mép ảnh cắt.
- Ca đã giải quyết: wb14 có hai box person trùng S3 trong prelabel; xem ảnh thấy chỉ có một người nên xóa box trùng.

## Bằng chứng

- `exports/before/`, `exports/after/`, `qc/review_log.csv` (các dòng reviewer Đỗ Thị Huyền), `qc/qc_form.csv`.
- Báo cáo nhóm, mục "Before/after và ca khó".
