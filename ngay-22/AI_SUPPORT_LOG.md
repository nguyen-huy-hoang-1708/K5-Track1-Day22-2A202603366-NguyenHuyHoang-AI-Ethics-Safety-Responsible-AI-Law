# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn ngành và tìm case | Claude (Claude Code) gợi ý ngành Mobility và 3 sự cố: Uber ATG Tempe 2018, Tesla Autopilot (NHTSA EA22002), Cruise kéo lê người đi bộ 2023 | Đồng ý chọn ngành Mobility và 3 case trên | Mở nguồn gốc: báo cáo NTSB HAR-19/03, ODI Resume EA22002 của NHTSA, thông cáo DMV California, bài TechCrunch. Cả 3 case có thật |
| Kiểm số liệu | AI ban đầu nhớ "467 vụ, 13 vụ tử vong" cho Tesla và "5,6 giây" cho Uber; tìm kiếm web không xác nhận được ngay | Yêu cầu đối chiếu với file PDF gốc | Đọc văn bản PDF gốc: 467 vụ là số còn lại sau khi lọc từ 956 vụ, 13 vụ tử vong / 14 người chết (khớp); 5,6 giây khớp NTSB. Bổ sung số 211/111/145 và 34% từ đúng trang nguồn |
| Bỏ số liệu không kiểm được | AI định dùng ngày va chạm 02/10/2023, tốc độ xe và tiền phạt 500.000 USD của Bộ Tư pháp cho case Cruise | Yêu cầu chỉ giữ số có trong nguồn mở được | Trang Bộ Tư pháp và CBS không mở được (rỗng / 403), bài TechCrunch không ghi ngày va chạm: **bỏ** các số này, chỉ giữ 20 feet, 1,5 triệu USD, ngày 24/10/2023 |
| Sửa câu sai so với nguồn | AI viết ban đầu "Uber không có hệ thống theo dõi sự tập trung của người vận hành" | Đọc lại phần Findings của NTSB | NTSB nói Uber có camera trong cabin nhưng hiếm khi xem lại, và chỉ thêm giám sát thời gian thực sau tai nạn: sửa câu theo đúng nguồn |
| Viết bản nháp Brief Case, Harm Map, Snapshot | AI soạn bản nháp tiếng Việt theo khung của đề | Đọc lại, đối chiếu từng con số với nguồn [n] | Ghi "Chưa đủ dữ liệu để đánh giá" ở Probability, Frequency khi nguồn không có mẫu số hoặc khoảng thời gian; layer case Cruise ghi rõ là giả thuyết |
| Bảng của bàn | AI chép bảng chung của bàn (do bàn thảo luận và chốt) vào file mục 6 | Cùng bàn (Trương Anh Đức — Y tế, tôi — Mobility) thảo luận, chốt phần A và B | Kiểm mỗi kết luận phần B có case dẫn chứng cụ thể; dòng Mobility khớp với Snapshot và Harm Map của tôi |
