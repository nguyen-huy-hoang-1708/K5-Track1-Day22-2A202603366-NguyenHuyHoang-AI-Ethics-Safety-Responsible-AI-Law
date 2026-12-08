# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 3
- Thành viên và ngành: Trương Anh Đức — Y tế / symptom checker / health assistant; Nguyễn Huy Hoàng — Mobility / autonomous driving

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế (Trương Anh Đức) | **Cao:** chạm tới sức khỏe, tính mạng; sai một lần khó sửa; AI chủ yếu **gợi ý** cho bác sĩ hoặc trả lời người bệnh; bệnh nhân không biết mình được AI chấm điểm nên không phản đối được | **Injury** (nguy cơ, ở 2/2 case) · **Misinformation** (cảnh báo lâm sàng sai ở case Epic, lời khuyên sức khỏe sai ở case Tessa) | Model và dữ liệu huấn luyện (**giả thuyết**, case Epic Sepsis Model); Safety system (**giả thuyết**, case Tessa) | **Cao:** kiểm định độc lập trước khi triển khai; bác sĩ duyệt cảnh báo trước khi ra y lệnh; chatbot chuyển sang người thật khi gặp chủ đề nguy hiểm; theo dõi tỷ lệ bỏ sót và tỷ lệ gạt |
| Mobility / autonomous driving (Nguyễn Huy Hoàng) | **Cao:** AI trực tiếp điều khiển phanh, đánh lái trong tích tắc; lỗi hệ thống ảnh hưởng trực tiếp tới tính mạng; người đi bộ, người tham gia giao thông không biết và không có quyền từ chối rủi ro | **Injury** (tổn hại thể chất, tử vong, ở 3/3 case) · Financial / reputational loss · **Misinformation** với cơ quan quản lý (case Cruise) | **Safety system** (có căn cứ từ báo cáo NTSB ở case Uber; có căn cứ từ NHTSA ở case Tesla, kèm yếu tố UX; **giả thuyết** ở case Cruise) | **Cao, 3 lớp:** (1) giám sát liên tục khi vận hành, kèm theo dõi sự tập trung của tài xế; (2) kiểm duyệt an toàn độc lập trước khi triển khai thương mại; (3) báo cáo minh bạch, đầy đủ cho cơ quan quản lý sau sự cố |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả hai ngành đều **Cao** vì chạm tới tính mạng. Bàn đánh giá **Mobility cao hơn một bậc**: ở Mobility AI **trực tiếp hành động** (phanh, đánh lái) và hậu quả tử vong đã xảy ra, không có người kịp xen vào; ở Y tế, trong 2 case của bàn, AI chủ yếu **gợi ý** (cảnh báo cho bác sĩ, lời khuyên của chatbot), và tổn hại thể chất mới là nguy cơ, nguồn chưa xác nhận | Uber ATG Tempe 2018, người đi bộ tử vong (Hoàng — Mobility); Epic Sepsis Model, bỏ sót 67% ca sepsis nhưng chưa có bằng chứng bệnh nhân bị hại (Đức — Y tế) |
| Harm nào hay lặp lại? | **Injury** lặp lại ở **cả hai ngành** (5/5 case): đã xảy ra ở Mobility, là nguy cơ ở Y tế. Điểm chung: người chịu hại chính thường **không dùng sản phẩm** (người đi bộ, bệnh nhân nội trú). **Misinformation** cũng xuất hiện ở cả hai ngành (3/5 case), nhưng khác bản chất: ở Y tế là AI đưa thông tin sai cho người dùng, ở Mobility là doanh nghiệp báo cáo thiếu cho cơ quan quản lý | Injury: Uber ATG Tempe 2018 (Hoàng — Mobility); Cruise kéo lê người đi bộ 2023 (Hoàng — Mobility); Epic Sepsis Model (Đức — Y tế). Misinformation: chatbot Tessa của NEDA (Đức — Y tế); Cruise 2023 (Hoàng — Mobility) |
| Layer nào hay bắt đầu lỗi? | **Safety system** xuất hiện nhiều nhất (4/5 case) và ở cả hai ngành; lỗi thường không chỉ nằm ở model mà ở chỗ hệ thống không chặn, không dừng, không chuyển người. Mức độ chắc chắn: chỉ **2 case có căn cứ** từ cơ quan điều tra (Uber, Tesla, đều thuộc Mobility); **ở Y tế cả 2 case đều là giả thuyết**, vì nguồn không công bố kiến trúc. Vì vậy kết luận này chắc chắn cho Mobility, còn với Y tế chỉ là giả thuyết | Uber ATG Tempe 2018, có căn cứ NTSB (Hoàng — Mobility); Tesla Autopilot EA22002, có căn cứ NHTSA (Hoàng — Mobility); chatbot Tessa của NEDA, giả thuyết Safety system (Đức — Y tế); Epic Sepsis Model, giả thuyết Model và dữ liệu (Đức — Y tế) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Hai ngành cần hai kiểu kiểm soát khác nhau. **Mobility cần guardrail tự động chặt hơn** (phanh khẩn cấp độc lập, dừng ngay sau va chạm), vì con người không phản ứng kịp trong 1–2 giây. **Y tế cần human-in-the-loop chặt hơn**, vì thường còn thời gian để người duyệt: bác sĩ duyệt cảnh báo trước khi ra y lệnh, chuyên gia duyệt nội dung chatbot, và không được bỏ người trực khỏi kênh hỗ trợ người bệnh. Cả hai ngành đều cần kiểm định độc lập trước khi triển khai | Uber ATG Tempe 2018, tài xế an toàn không kịp can thiệp (Hoàng — Mobility); chatbot Tessa của NEDA, thay đường dây có người trực bằng chatbot rồi phải gỡ (Đức — Y tế); Epic Sepsis Model, hàng trăm bệnh viện triển khai không tự kiểm định (Đức — Y tế) |
