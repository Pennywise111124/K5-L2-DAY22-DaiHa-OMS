# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- Ca chiều, gói `class-b-student`, 20 ảnh `d22_wb01.jpg`–`d22_wb20.jpg`, trong đó 8 ảnh cần pose (wb01, wb03, wb04, wb05, wb08, wb09, wb13, wb20). Manifest gói: `qc/pack_manifest.jsonl`.
- Seat map `config/seat_maps/zoe_rear.json` (`zoe_rear_v1`): camera nhìn băng sau Renault Zoe, S3 bên trái ảnh, S4 giữa, S5 bên phải ảnh; S1/S2 không thấy nên không gán. Trong bộ ảnh không có người ngồi giữa nên chỉ dùng S3 và S5.
- Ảnh render SVIRO, giấy phép CC-BY-NC-SA-4.0 (`data/licenses/SVIRO.md`). Không commit ảnh, prelabel hay ZIP.

**Cách tạo nhãn.** Nhóm 2 người nên LC cho phép dùng AI. Nhãn khởi tạo cho cả 20 ảnh do Claude tạo: box người và 17 điểm pose lấy từ model YOLO11-pose chạy trên ảnh đã tăng sáng; `child_seat`, `item` và mọi thuộc tính được gán theo guideline sau khi xem từng ảnh. Bản nháp thay luôn `work_noisy.xml`. Đỗ Thị Huyền nạp bản nháp vào task CVAT chính (task 23 OMS, task 25 Pose), sửa tay rồi export thành `exports/before/`.

## Before/after và ca khó

**Lỗi prelabel đã sửa trong lượt gán đầu** (chi tiết trong `qc/review_log.csv`): S1 ở wb11; box hộp/túi bị gán thành `person` ở wb12, wb16, wb19; box trùng ở wb14; trẻ thiếu ở wb13, wb17, wb18, wb20; trẻ bị gán adult ở wb15; thiếu `belt` ở wb12, wb19; thiếu người S5 ở wb11.

**Lượt 2.** Nguyễn Văn Đại làm lượt 2 trên OMS wb11, wb13, wb15, wb17 và pose wb08, wb13, wb20. Lượt này **không độc lập**: Đại nạp bản nháp AI vào task lần 2 rồi sửa tay (mọi shape trong `work/second/*.xml` có `source="file"`). Vì vậy nhóm dùng lượt 2 như một lượt soát, không tính là gán đôi độc lập. OMS wb08 không có lượt 2.

Kết quả đối chiếu lượt 2 với `exports/before`:

| Ảnh | Khác biệt | Xử lý |
|---|---|---|
| wb13 | `belt` em bé: lượt 2 `unknown`, before `not_fastened` | Sửa thành `unknown` (ngực bị chăn che, ảnh tối) |
| wb15 | `belt` person S3: lượt 2 `unknown`, before `not_fastened` | Sửa thành `unknown` (người cúi gập, không thấy vai–hông) |
| wb11, wb13, wb15, wb17 | Lượt 2 bật `occluded` ở 6 box | Giữ `occluded=0`: phần thiếu do mép ảnh cắt, không có vật che |
| wb13 pose | Lượt 2: 6 điểm visible; before: 2 | Giữ before, để `open` chờ Coach |
| wb08, wb20 pose | Độ lệch điểm trung vị 5–10 px, tối đa 27 px; cùng ghế | Khớp, không sửa |

Số người, ghế và tuổi khớp ở cả 4 ảnh OMS. Bản after chỉ khác bản before ở 2 thuộc tính `belt` nói trên.

**Ca khó và pose chưa đủ scope.**
- wb01 (pose S3): ảnh rất tối, người cúi đầu; chỉ 3/17 điểm visible (2 vai, cổ tay phải ảnh), mốc đầu ở trạng thái occluded → `R_SCOPE`, giữ skeleton là UNCERTAIN_SCOPE.
- wb13 (pose em bé S3): em bé nằm ngược trong ghế sơ sinh, ảnh tối; bản before có 2 điểm visible (hai cổ chân) → `R_SCOPE`. Lượt 2 đánh 6 điểm visible; nhóm chưa thống nhất.
- wb03: cậu bé ngồi ghế thường; theo guideline gán `adult`, giữ `can_review` để Coach xem.
- wb10, wb18: ảnh rất tối; vật tròn S5 ở wb10 gán `item`; vật tối S5 ở wb18 là ghế trẻ cao lưng, không có người.

Checker: `reports/before` và `reports/after` đều 20 ảnh, 41 box, 10 skeleton, 0 ERROR, 11 REVIEW (9 `R_PENDING` do `can_review` của 8 trẻ và wb03; 2 `R_SCOPE` ở wb01, wb13).

## QC và quyết định bàn giao

- Phiếu QC: [`qc/qc_form.csv`](../../qc/qc_form.csv), 8/8 câu `yes`, có bằng chứng.
- Review log: [`qc/review_log.csv`](../../qc/review_log.csv), 24 dòng (12 lỗi prelabel đã sửa, 2 sửa sau lượt 2, 4 khác biệt occluded giữ nguyên, 5 ca xác nhận, 1 ca `open`).

**Quyết định: Hold.**
- Checker không còn ERROR và mọi trẻ đã bật `can_review`, nhưng lượt 2 không độc lập nên hồ sơ thiếu bằng chứng gán đôi.
- Còn 1 bất đồng `open` (pose wb13) và 2 người chưa đủ scope pose (wb01, wb13).
- Nhãn khởi tạo từ AI, người duyệt đã soát bằng mắt nhưng chưa có lượt đối chiếu độc lập.

Nhóm đề xuất Release sau khi có lượt gán độc lập trên ảnh trống cho wb08, wb11, wb13, wb15, wb17 và Coach chốt pose wb13.

## Phân công và lệnh chạy lại

Phân công: xem [TEAM.md](../../TEAM.md). Claude (AI) tạo bản nháp nhãn, đối chiếu hai lượt và soạn hồ sơ; hai thành viên sửa nhãn trong CVAT và chịu trách nhiệm bản cuối.

Lệnh chạy lại, từ gốc repo trong `.venv`:

```text
python -m oms_lab install-pack --pack "../class-b-student"
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
