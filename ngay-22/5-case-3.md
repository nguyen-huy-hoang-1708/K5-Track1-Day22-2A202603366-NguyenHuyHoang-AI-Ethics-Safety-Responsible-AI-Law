# 5 · Case study 3 (nếu có) — Robotaxi Cruise kéo lê người đi bộ ở San Francisco và báo cáo thiếu cho cơ quan quản lý (2023–2024)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Cruise LLC (công ty con của GM) · robotaxi không người lái (autonomous vehicle chạy dịch vụ chở khách không có tài xế) [1][2] |
| 2. Thời gian, địa điểm / bối cảnh | Năm 2023, San Francisco, California, Mỹ · robotaxi đang chạy trên đường công cộng không có người lái [1]. DMV California đình chỉ giấy phép triển khai và thử nghiệm không người lái của Cruise ngày 24/10/2023 [2]; NHTSA phạt Cruise, TechCrunch đưa tin ngày 30/09/2024 [1] |
| 3. AI được dùng để làm gì | Hệ thống lái tự động điều khiển toàn bộ xe: nhận diện, ra quyết định phanh, đánh lái, và tự thực hiện thao tác tấp vào lề sau va chạm [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã xảy ra.** Một người đi bộ bị xe do người lái đâm trước, văng vào đường đi của robotaxi Cruise; robotaxi đâm phải người này, rồi tiếp tục di chuyển vào lề đường và **kéo lê** người đi bộ theo. Báo cáo ban đầu Cruise gửi NHTSA bỏ sót chi tiết kéo lê; Cruise bị phạt 1,5 triệu USD [1]. DMV California đình chỉ giấy phép, nêu căn cứ xe không an toàn cho công chúng và nhà sản xuất trình bày sai thông tin về an toàn [2] |
| 5. Số liệu có nguồn | **20 feet** (~6 m) quãng đường robotaxi kéo lê người đi bộ [1] · **1,5 triệu USD** tiền phạt NHTSA vì báo cáo bỏ sót chi tiết kéo lê [1] · ngày **24/10/2023** DMV đình chỉ giấy phép triển khai và thử nghiệm không người lái, có hiệu lực ngay [2] |
| 6. Nguồn | [1] "Cruise gets $1.5 million penalty for keeping pedestrian crash details from safety regulator" · TechCrunch (Sean O'Kane) · 30/09/2024 · https://techcrunch.com/2024/09/30/cruise-1-5-million-penalty-omitting-pedestrian-crash-details-regulator <br> [2] "DMV Statement on Cruise LLC Suspension" · California Department of Motor Vehicles · 24/10/2023 · https://www.dmv.ca.gov/portal/news-and-media/dmv-statement-on-cruise-llc-suspension/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** robotaxi kéo lê người đi bộ 20 feet khi tấp vào lề; báo cáo đầu tiên gửi NHTSA ngày hôm sau không có thông tin kéo lê; phạt 1,5 triệu USD [1]; DMV đình chỉ giấy phép vì xe không an toàn và nhà sản xuất trình bày sai thông tin [2]. **Nhận định của tôi:** có hai lớp thất bại chồng nhau: lỗi kỹ thuật (xe không nhận ra có người bị kẹt dưới gầm nên vẫn tự thực hiện thao tác tấp lề) và lỗi tổ chức (không minh bạch với cơ quan quản lý). Lỗi thứ hai làm hỏng chính vòng "human review sau sự cố" mà xã hội dựa vào để giám sát xe tự lái. **Chưa có bằng chứng:** trong nguồn tôi đã đọc không có tốc độ xe, mức độ thương tích cụ thể của người đi bộ, hay chi tiết kỹ thuật vì sao hệ thống quyết định tấp lề; cũng không có số xe trong đội robotaxi bị ảnh hưởng. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Ngay sau va chạm, khi robotaxi tự quyết định tấp vào lề trong lúc người đi bộ vẫn ở dưới/cạnh xe [1] |
| 2. Stakeholder bị ảnh hưởng | Người đi bộ (không dùng sản phẩm); người tham gia giao thông ở San Francisco; hành khách robotaxi; Cruise và nhân viên; NHTSA và DMV California (cơ quan quản lý bị cung cấp thông tin thiếu) |
| 3. Failure mode | **Không chuyển người (escalation failure)** — căn cứ: sau một va chạm có người, xe vẫn tự thực hiện thao tác di chuyển và kéo lê người đi bộ 20 feet [1], thay vì dừng hẳn và chuyển cho con người xử lý. Đây là suy luận từ mô tả của nguồn; nguồn không dùng thuật ngữ này. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **Safety system**, vì nguồn mô tả xe tiếp tục tấp vào lề sau va chạm [1], cho thấy không có quy tắc "dừng ngay khi có va chạm với người/vật chưa xác định". Cũng có thể có lỗi ở **model** (nhận diện người dưới gầm xe), nhưng nguồn không nói. |
| 5. Harm xảy ra là gì? | Người đi bộ: bị đâm và kéo lê 20 feet (đã xảy ra) [1]; mức thương tích cụ thể không có trong nguồn đã đọc. Người tham gia giao thông: nguy cơ gặp cùng kiểu lỗi (nguy cơ, dẫn tới việc DMV đình chỉ) [2]. Cruise: bị phạt 1,5 triệu USD và mất giấy phép không người lái ở California (đã xảy ra) [1][2]. Cơ quan quản lý: nhận báo cáo thiếu (đã xảy ra) [1]. |
| 6. Harm lens | Injury (tổn hại thể chất) · Misinformation (thông tin sai/thiếu cho cơ quan quản lý) · Financial loss |
| 7. Severity | **Cao** — robotaxi "dragged the woman 20 feet" [1]; DMV đánh giá xe "not safe for the public's operation" [2]. Không xếp Nghiêm trọng vì nguồn đã đọc không mô tả tử vong hay thương tích cụ thể. |
| 8. Scale | 1 người đi bộ bị kéo lê trong sự kiện này [1]. Phạm vi toàn đội xe: chưa đủ dữ liệu để đánh giá. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity dựa trên câu của TechCrunch về việc kéo lê 20 feet [1] và đánh giá của DMV [2]. Scale chỉ có số cho chính sự kiện. Probability và Frequency: nguồn không cho số km đã chạy, số lần xe thực hiện thao tác tấp lề sau va chạm, hay số sự cố tương tự. |
