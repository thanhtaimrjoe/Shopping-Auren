---
id: spec-process
status: approved
owner: Yano
decided_by: AI-delegated
updated: 2026-11-29
supersedes: []
---

# 09 — Quy trình có cổng duyệt

Áp dụng từ commit `5036b2f` (DEC-047, merged vào `main`). File này chỉ nói **ai duyệt gì, khi nào**. Hành vi vẫn ở `02`, vận hành vẫn ở `07`.

## 1. Vai trò

| Vai | Ai | Quyết gì |
|---|---|---|
| PO | Yano | Làm gì, vì sao, phạm vi, hành vi người dùng thấy |
| PM | Yano | Thứ tự, kế hoạch, rủi ro, chất lượng, go/no-go |
| Dev team | AI | Đề xuất phương án, code, test, đưa bằng chứng |

## 2. Chọn luồng theo mức rủi ro

| Mức | Ví dụ | Cổng bắt buộc |
|---|---|---|
| Nhỏ | sửa CSS, câu chữ, bug không đổi hành vi đã chốt; cập nhật bản vá dependency cùng major, không breaking change | G1, G5, G6 |
| Thường | tính năng hoặc đổi hành vi | G1 → G6 |
| Cao | schema, migration, RLS, auth, xoá dữ liệu, thêm dependency mới, đổi major / breaking change, đổi kiến trúc | G1 → G7 |

Không chắc mức nào thì chọn mức cao hơn.

"Thêm dependency **mới**" là kéo một gói chưa có vào `package.json`. Nâng version của gói đã có trong cùng major, không breaking change, **không** tính là thêm dependency — xem DEC-049.

## 3. Các cổng

| Cổng | AI nộp | PM/PO duyệt khi |
|---|---|---|
| G1 Yêu cầu | Issue: vấn đề, ID liên quan, tiêu chí nghiệm thu, ngoài phạm vi | Tự nói lại được yêu cầu |
| G2 Kế hoạch | Danh sách task, ước lượng, rủi ro, phụ thuộc | Đồng ý thứ tự và cái bị hoãn |
| G3 Thiết kế | Tối đa 2 phương án, ưu/nhược, ảnh hưởng dữ liệu | Chọn 1 phương án và hiểu vì sao |
| G4 Code | PR nhỏ, một issue, tóm tắt thay đổi bằng lời thường | Hiểu file nào đổi và để làm gì |
| G5 Test | Lệnh đã chạy + output theo từng tiêu chí nghiệm thu | Mọi tiêu chí có bằng chứng, đã UAT |
| G6 Release | CI xanh, cách rollback, kiểm tra sau deploy | PO tự merge (go/no-go) |
| G7 Backup & rút kinh nghiệm | Bản backup trước khi đụng dữ liệu, ghi chú sau release | Đã có backup và biết cách khôi phục |

## 4. Cách duyệt

PM/PO comment trên Issue hoặc PR: `Duyệt G<n>` hoặc `Trả lại G<n>: <lý do>`. AI không được tự ghi dòng này và không sang cổng kế tiếp khi chưa có.

## 5. Học sau mỗi vòng

Trước khi merge, PM viết 3 dòng vào PR: đã đổi gì, rủi ro lớn nhất, một điều mới học được.
