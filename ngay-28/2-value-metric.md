# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md).

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Ở cấp hội thoại thì Cao: log ghi rõ cuộc nào trợ lý tự đóng, cuộc nào có cờ chuyển người. Ở cấp kết quả kinh doanh (đăng ký khóa) thì Thấp: phụ huynh đăng ký còn vì giáo viên, giá, lời giới thiệu, và lịch học thử đặt qua trợ lý mới là 180 lịch, chưa có nhóm đối chứng |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Containment 70% đo bằng eval và chạy thử (Đề bài A): 2.100 cuộc tự xong, 900 cuộc (30%) vẫn cần tư vấn viên |

## Hai sản phẩm thật để so

Đã mở trang giá ngày 15/12/2026.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trả lời tin nhắn khách tự động, chuyển người khi cần | Outcome: khách xác nhận đã xong, hoặc không hỏi thêm sau câu trả lời của Fin; tối đa 1 lần mỗi hội thoại; không tính khi khách đòi gặp người | 0,99 USD / outcome (khoảng 25.740đ theo tỷ giá 26.000đ), có cam kết tối thiểu hàng tháng | https://www.intercom.com/pricing | 15/12/2026 |
| Tidio Lyro AI Agent | Chatbot AI trả lời khách trên website và mạng xã hội | Gói theo số hội thoại mỗi tháng (AI và người dùng chung hạn mức), một hội thoại tính 1 đơn vị dù bao nhiêu tin | Starter 33 USD/tháng cho 50 hội thoại; Growth từ 63 USD/tháng cho 100 hội thoại | https://www.tidio.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage theo job hoàn thành, tức tính tiền mỗi hội thoại hoàn thành (trợ lý tự đóng, không chuyển tư vấn viên trong 24 giờ), 5.900đ/hội thoại, không tính tiền cuộc phải chuyển người.
2. Attribution và autonomy, bằng chứng: autonomy Trung bình (containment 70% theo eval và chạy thử) và attribution Cao ở cấp hội thoại nhờ cờ chuyển người trong log, nhưng Thấp ở cấp đăng ký khóa, nên đếm cái log chứng minh được (hội thoại xong) chứ không đếm lịch học thử hay học viên đăng ký.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: không lệch nhiều, vì ma trận gợi ý usage khi autonomy ở mức trung bình; mình không bán theo ghế vì trợ lý không thay một "người dùng" nào, và không bán theo lịch học thử vì trung tâm sẽ tranh cãi "phụ huynh đăng ký vì giáo viên chứ không vì chatbot"; cách đếm này giống Intercom (trả theo việc xong, không trả khi chuyển người) nên trung tâm dễ hiểu là "chỉ trả cho tin nhắn bot làm xong thay tư vấn viên".

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid. Doanh thu đã tự co giãn theo số hội thoại xong, và mức trần 12,6 triệu/tháng (70% lương 2 tư vấn viên) đủ để trung tâm thấy luôn rẻ hơn thuê người. Hành vi làm mình lỗ là trung tâm có nhiều câu hỏi lạ khiến containment tụt dưới 54% (mình vẫn trả tiền mô hình cho mọi cuộc thử); cách chặn là ngưỡng sống còn ở Trạm 3, không phải phí nền.
