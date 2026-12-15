# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Người duyệt mua: giám đốc trung tâm; với EduManager còn có người phụ trách sản phẩm và pháp chế của họ.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Chi tiết từng rủi ro và ai chịu: [`bang-chung/1-rui-ro-trach-nhiem.md`](bang-chung/1-rui-ro-trach-nhiem.md). Trợ lý chỉ trả lời từ bảng học phí, lịch khai giảng và ưu đãi do trung tâm nhập và tự duyệt trong trang quản trị; câu nào không có trong bảng (giảm giá riêng, cam kết đầu ra, hoàn tiền) thì trợ lý không đoán mà trả lời "Em chuyển tư vấn viên, sáng mai trung tâm gọi lại anh/chị" và bật cờ chuyển người. Hôm nay mới có số containment 70% từ eval và chạy thử; tỷ lệ trả lời sai chưa đo, sẽ đo trên 150 cuộc QA mỗi tháng (5%) ở 5 trung tâm tháng 1 và ghi vào báo cáo eval. Khi trợ lý nói sai một con số (ví dụ học phí cũ), trung tâm được giữ đúng giá đã niêm yết, mình gửi tin đính chính cho phụ huynh trong 24 giờ và không tính tiền cuộc đó; trung tâm có nút tắt trợ lý ngay trong EduManager.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu gồm tin nhắn của phụ huynh trên Zalo OA và fanpage, tên, tài khoản Zalo, trình độ và độ tuổi của con, lịch học thử. Không dùng để huấn luyện mô hình: mình gọi mô hình qua API với điều khoản nhà cung cấp không dùng dữ liệu API để huấn luyện (tên nhà cung cấp và đoạn điều khoản đính kèm hợp đồng trước 22/12/2026), và không dùng tin nhắn của trung tâm này để trả lời trung tâm khác. Log lưu 90 ngày để QA rồi xoá; trung tâm là bên kiểm soát dữ liệu, mình là bên xử lý theo Nghị định 13/2023/NĐ-CP và Luật Bảo vệ dữ liệu cá nhân, có hợp đồng xử lý dữ liệu ký cùng hợp đồng dịch vụ.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Kênh và lịch sử tin nhắn vẫn nằm trong Zalo OA và fanpage của chính trung tâm, mình không giữ kênh; lịch học thử đã nằm trong EduManager. Phần mình giữ (log hội thoại 90 ngày, bảng học phí, kịch bản) trung tâm tự xuất ra CSV bất kỳ lúc nào trong trang quản trị. Hợp đồng cam kết báo trước 60 ngày nếu ngừng dịch vụ, gửi bản xuất toàn bộ dữ liệu, rồi xoá trong 30 ngày có biên bản xoá; trung tâm tắt trợ lý thì Zalo OA quay về trả lời bằng người như trước, không mất gì.

## Bộ bằng chứng

Ghi chú: các lab Day 21–27 của mình làm trên sản phẩm khác (đặt vé xe, hoàn phí giao trễ, ShopViết, Keeply). Vì vậy với trợ lý tư vấn này, mình viết lại các tài liệu theo đúng khung của từng ngày, nằm trong [`bang-chung/`](bang-chung/). Số trong đó là số của đề bài A, chưa phải số đo của khách thật; thứ chỉ đo được khi có khách (tỷ lệ trả lời sai, rời bỏ) ghi rõ người làm và deadline.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Containment 70% trên 3.000 cuộc chạy thử (2.100 tự xong, 900 chuyển người: xin giảm giá, khiếu nại, phụ huynh muốn gặp người). Còn thiếu tỷ lệ trả lời sai: Đinh Hoàng Phong đo trên 150 cuộc QA theo cách làm bộ ca và rubric của Day 21, bổ sung trước 15/01/2027 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Đã có | [`bang-chung/1-rui-ro-trach-nhiem.md`](bang-chung/1-rui-ro-trach-nhiem.md): 5 rủi ro (sai học phí, hứa ngoài phạm vi, không chuyển người, lộ dữ liệu phụ huynh, đặt trùng lịch), mỗi rủi ro có guardrail và ai chịu; quyền dừng của giám đốc trung tâm, startup và EduManager |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Đã có | [`bang-chung/2-cong-luat-dung.md`](bang-chung/2-cong-luat-dung.md): 3 cổng (chạy thử → thu tiền ở containment ≥ 60%, 5 → 30 trung tâm, mở ngách) và 4 luật dừng (containment < 54% hai tuần, 1 lần báo sai học phí bị khiếu nại, lộ dữ liệu, biên < 50%); tắt trợ lý thì Zalo OA quay về người trực |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Tab `cost`, `price`: chi phí 1.821đ mỗi hội thoại xong, giá 5.900đ, biên lãi gộp 69,1%, ngưỡng containment 54% so với eval 70% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Đã có | [`bang-chung/3-operating-dashboard.md`](bang-chung/3-operating-dashboard.md): 7 chỉ số ba tầng có ngưỡng xanh/vàng/đỏ nối với file Excel (đèn bật trước: containment, ngưỡng 54%); 5 chỉ số còn XÁM vì chưa có khách thật, Đinh Hoàng Phong điền số 5 trung tâm tháng 1 trước 31/01/2027 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 con số ở mục dưới, gửi giám đốc trung tâm ngày 1 hàng tháng và hiện trong EduManager |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Tin nhắn trợ lý trả lời xong thay tư vấn viên | 2.100 cuộc (khoảng 945 cuộc buổi tối, cuối tuần) | Đúng việc họ đang trả lương ca tối |
| Lịch học thử trợ lý đặt | 180 lịch | Lịch học thử là đầu vào doanh thu của trung tâm |
| Học phí kỳ vọng từ các lịch đó | 324.000.000đ (180 × 30% × 6.000.000đ) | Nói bằng tiền vào; ghi rõ là kỳ vọng, chưa phải đăng ký thật |
| Tiền trả cho trợ lý so với 2 tư vấn viên ca tối | 12.390.000đ so với 18.000.000đ (rẻ hơn 5.610.000đ) | So trực tiếp với dòng lương họ đang ký |
