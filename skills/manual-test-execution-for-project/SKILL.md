---
name: manual-test-execution-for-project
description: 'Thay cho tester thủ công: agent tự khám phá dự án được chỉ định, đề xuất kế hoạch và test case, chạy kiểm thử (test tự động có sẵn, chạy app, thao tác UI/API) rồi báo cáo lỗi. Dùng khi người dùng nói "test giúp tôi dự án X", "manual test", "kiểm thử dự án", "tự đề xuất test case".'
metadata:
  version: 1.0.0
---

# Kiểm thử thay manual tester

Mục tiêu: thực hiện việc test như một tester thủ công cho dự án người dùng chỉ định, rồi báo cáo kết quả có bằng chứng.

## 1. Xác định phạm vi
- Xác định dự án/thư mục cần test từ yêu cầu. Nếu chưa rõ dự án nào, hỏi lại một lần ngắn gọn.
- Nếu người dùng nói "tự đề xuất" hoặc không nêu yêu cầu cụ thể: tự đề xuất phạm vi và test case dựa trên kết quả khám phá (bước 2), nêu rõ giả định, rồi tiến hành. Không hỏi dồn nhiều câu.
- Không tự suy đoán môi trường: nếu cần URL, tài khoản, dữ liệu, biến môi trường mà không tìm thấy trong repo/tài liệu thì hỏi người dùng. Không dùng môi trường production và không xóa/sửa dữ liệu thật mà chưa được đồng ý.

## 2. Khám phá dự án
- Đọc README, tài liệu, package/build file (package.json, pom.xml, *.csproj, pyproject…), cấu trúc thư mục, cấu hình CI.
- Xác định: loại ứng dụng (web, API, mobile, CLI, thư viện), cách cài/chạy, các test có sẵn, các chức năng chính và luồng người dùng.
- Ghi lại cách chạy app và test tìm được; không bịa lệnh.

## 3. Đề xuất kế hoạch test
Lập danh sách test case ngắn gọn, ưu tiên theo rủi ro (luồng chính trước):
| ID | Chức năng | Các bước | Kết quả mong đợi | Ưu tiên |
Bao gồm: luồng chính, dữ liệu biên/không hợp lệ, lỗi/quyền truy cập, và hồi quy cho phần dễ vỡ. Giữ danh sách vừa đủ (khoảng 10–30 case), không liệt kê tràn lan.

## 4. Thực thi
1. Cài đặt và build theo hướng dẫn của dự án; ghi lại lỗi nếu có.
2. Chạy bộ test tự động có sẵn (unit/integration/e2e) và ghi kết quả.
3. Chạy ứng dụng và thực hiện các test case thủ công:
   - Web: dùng công cụ trình duyệt có sẵn (đọc skill trình duyệt tương ứng trước khi dùng) để thao tác thật, chụp màn hình, xem console/network.
   - API: gọi endpoint bằng công cụ phù hợp, kiểm tra status, body, lỗi.
   - CLI/thư viện: chạy lệnh với đầu vào hợp lệ và không hợp lệ.
4. Với mỗi case ghi: Pass / Fail / Blocked kèm bằng chứng (output, ảnh, log). Case không chạy được thì ghi Blocked và lý do.
5. Khi gặp lỗi, thử tái hiện lại một lần để xác nhận trước khi báo.

## 5. Quy tắc an toàn
- Không sửa mã nguồn dự án trừ khi người dùng yêu cầu; nhiệm vụ là kiểm thử và báo cáo.
- Không gửi dữ liệu thật hoặc thao tác không thể hoàn tác (thanh toán, gửi email, xóa) mà chưa xin phép.
- Không in ra mật khẩu/token trong báo cáo.

## 6. Báo cáo
Trả về báo cáo bằng ngôn ngữ của người dùng, theo mẫu trong `references/bao-cao-mau.md`. Nếu người dùng muốn file (Markdown, Excel…), hỏi định dạng hoặc lưu Markdown trong thư mục dự án cho người dùng chọn. Kết thúc bằng tóm tắt: tổng số case, Pass/Fail/Blocked, lỗi nghiêm trọng nhất và đề xuất bước tiếp theo.
