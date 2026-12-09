# Đánh giá Hiệu quả MSC – WASU

Web app lập kế hoạch tháng theo Must · Should · Could, tự đánh giá % từng hạng mục, tính % hoàn thành KPI và xếp loại.

- Link app: https://quanghuy001243.github.io/msc-wasu/
- Backend: Firebase dự án `msc-wasu` (Đăng nhập Google + Firestore)
- `firestore.rules`: luật bảo mật đã xuất bản trên Firebase. Khi sửa, dán lại vào Firebase Console → Firestore → Rules → Publish.
- Đổi quản trị: sửa `ADMIN_EMAILS` trong `index.html` **và** `adminEmails()` trong `firestore.rules`.

## Quy trình
1. Nhân viên lập 4 Must (bắt buộc), tối đa 2 Should, 1 Could → gửi quản lý duyệt. Gửi xong là khóa.
2. Quản lý duyệt (khóa kế hoạch) hoặc trả lại (nhân viên sửa và gửi lại).
3. Cuối tháng nhân viên tự đánh giá % từng hạng mục → app tính % hoàn thành KPI → gửi duyệt. Gửi xong là khóa.
4. Quản lý điều chỉnh % nếu cần rồi duyệt & chốt % KPI + xếp loại, hoặc trả lại để nhân viên đánh giá lại.

Cách tính mặc định: % KPI = Must × 70% + Should × 20% + Could × 10% (mỗi nhóm lấy trung bình % các hạng mục). Xếp loại A ≥ 90, B ≥ 75, C ≥ 60, còn lại D. Quản trị sửa được trong mục Thiết lập.
