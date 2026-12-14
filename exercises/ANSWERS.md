# Bài làm Ngày 27 · FinOps

Họ tên: TranVietTien

Mã sinh viên: 2A202603394

## Bài 1 · Unit economics

1. Haiku tốn $0.0005/call, bằng 1/20 mức $0.0100 của Sonnet. Tính trên ticket do agent giải quyết, Haiku tốn $0.6486 so với $0.1652 của Sonnet, tức gấp 3,93 lần. Chi phí chuyển 30 ticket cho người xử lý là $45 trên tổng $45.40 của Haiku (99,1%).
2. Gọi `h` là chi phí mỗi lần chuyển cho người xử lý. Sonnet có chi phí `(3.20 + 8h)/92`, Haiku có chi phí `(0.40 + 30h)/70`. Hai cấu hình hòa vốn tại `h = 1.872/22 ≈ $0.08509`.
3. Requests served và số token đo lượng công việc. Một cấu hình có thể giảm giá mỗi call nhưng phải gọi thêm lần nữa, dùng thêm tool hoặc chuyển nhiều ticket cho người xử lý. Cost per resolved ticket tính cả các chi phí này và chỉ ghi nhận đầu ra mà agent giải quyết được.

## Bài 2 · Visibility & attribution

1. Trong dữ liệu prod của lab, `acme` đứng đầu với $0.1320 (40,8%). Có $0.0270 (8,3%) chưa quy được về tenant. Kết quả xếp hạng còn phụ thuộc vào việc phân bổ khoản này. Chẳng hạn, nếu toàn bộ khoản đó thuộc `lawfirm`, tenant này sẽ lên $0.1430 và vượt `acme`.
2. Chuẩn hóa tag ở gateway trước khi gọi provider. Lấy `user_id` từ danh tính đã xác thực (kể cả service account), `feature` từ mapping của endpoint và `model` từ router sau khi chọn model. Sau khi điền từ các nguồn đó, từ chối trước khi phát sinh spend nếu vẫn thiếu trường bắt buộc. Cách này vẫn nhận các request hợp lệ khi client không gửi sẵn tag.
3. Bắt đầu bằng showback để tenant đối soát chi phí và sửa mapping. Rủi ro là tenant thiếu động lực tối ưu khi khoản chi mới xuất hiện trong báo cáo và chưa tác động trực tiếp đến ngân sách.

## Bài 3 · Routing & cascade theo Pareto

1. Với gate 90% và chi phí xử lý thủ công bằng 0, ngưỡng 0,6 cho resolution 90,5%, escalate 17,4% và tốn $0.00199/resolved ticket. Baseline Sonnet đạt 98,3% và tốn $0.00819/resolved ticket, nên cascade tiết kiệm 75,6%.
2. Khi mỗi lần chuyển cho người xử lý tốn $1.50, ngưỡng tối ưu trong các điểm đã quét tăng từ 0,6 lên 1,0. Tại 0,6 có 95 ticket cần người xử lý, so với 17 tại 1,0. Cascade tại 1,0 tốn $0.03454/resolved ticket, vẫn cao hơn gọi thẳng Sonnet ($0.03413).
3. Khi chi phí xử lý thủ công bằng 0, chỉ ngưỡng 1,0 đắt hơn baseline trong dải đã quét. Mọi ticket đều qua Haiku rồi Sonnet, nên resolution bằng baseline nhưng phải trả cả hai call. Chi phí tăng từ $0.00819 lên $0.00860/resolved ticket (5%). Khi chi phí xử lý thủ công là $1.50, mọi ngưỡng cascade đã quét đều đắt hơn baseline.
4. Dùng tập ticket thực tế có nhãn, tách khỏi tập dùng để chọn ngưỡng, và đo resolution theo loại ticket, ngôn ngữ và độ khó. Kiểm tra confidence có phản ánh xác suất đúng hay không, cùng p95 latency, p95 TTFT, chi phí retry và chi phí xử lý thủ công khi chạy canary.

## Bài 4 · Prompt caching

1. Với Sonnet, hit rate hòa vốn là 20,8% cho TTL 5 phút và 51,3% cho TTL 1 giờ. TTL 1 giờ đáng dùng khi có đủ lượt tái sử dụng sau 5 phút để bù phí ghi cao hơn. So sánh hệ số chi phí prefix `2 − 1.95 × hit_rate_1h` với `1.25 − 1.20 × hit_rate_5m` trên traffic thực tế.
2. Cache so khớp prefix từ đầu. Đổi order ID ở segment đầu làm đổi khóa của cả prefix, khiến request miss và vẫn trả phí ghi. Mô phỏng ghi nhận 2/10 hit khi order ID đứng đầu (do ID lặp) và 9/10 khi phần ổn định đứng đầu.
3. Với hit rate 80%, output 500 token tốn $0.005 trên tổng $0.01004/request, tức 49,8%. Có thể giới hạn độ dài output và yêu cầu câu trả lời ngắn gọn hơn, sau đó đo lại resolution.
4. Thí nghiệm llama.cpp là phần tùy chọn và chưa được chạy.

## Bài 5 · Semantic-cache trap

1. Tại ngưỡng 0,85, có 7 false hit trên 8 hit (87,5%). Ví dụ, khách hỏi trạng thái một đơn hàng có thể nhận trạng thái của đơn khác, gây trả sai thông tin hoặc lộ dữ liệu khách hàng. Thêm entity guard giữ được 1 hit đúng và loại cả 7 false hit trên tập này.
2. Tại 0,95, cả 16 cặp đều miss, bao gồm tất cả paraphrase đúng. False-hit rate về 0 vì không có hit, đồng thời cache cũng không tiết kiệm được lượt gọi nào.
3. So sánh tập entity chỉ xét các từ có chữ số. Hai câu có cùng mã đơn nhưng khác phủ định, khác ngày viết bằng chữ hoặc khác ý định như «hủy đơn» và «đổi địa chỉ» vẫn có thể qua guard.
4. Embedding thật có thể cải thiện recall nếu điểm paraphrase tăng nhiều hơn điểm near-miss. Nếu cả hai cùng tăng, near-miss vẫn có thể qua ngưỡng. Cần đo số hit đúng và false-hit rate trên cùng tập nhãn để xác định tác động. Phần đo với Gemini chưa được chạy.

## Bài 6 · Log sampling

1. Giữ 8.538 trong 50.000 log, giảm 5,86 lần và giữ đủ 98/98 log ERROR. Tỷ lệ giảm thấp hơn 10–100 lần vì toàn bộ log của trace lỗi, cảnh báo, chậm hoặc tốn kém được giữ, rồi mới áp tỉ lệ 10% INFO và 1% DEBUG cho các trace bình thường.
2. Cùng một bucket giữ các log cùng level của trace theo một quyết định nhất quán. Mọi trace bình thường được chọn giữ DEBUG cũng giữ INFO, nên người debug thấy được trình tự các bước thay vì các dòng rời rạc.
3. Head sampling quyết định ở đầu request, khi tổng latency, tổng cost và lỗi cuối trace chưa biết. Nó có thể bỏ cả trace sau đó vượt 10 giây, vượt $1 hoặc phát sinh ERROR/WARN.
4. Tăng tỷ lệ lấy mẫu trace bình thường ở feature đang điều tra trong một khoảng thời gian giới hạn. Đặt ngân sách theo số event và dung lượng, giảm tỷ lệ ở các nhóm ít cần phân tích, giữ nguyên quy tắc lưu toàn bộ trace bất thường.

## Bài 7 · Cut-validation gate

1. Haiku-only rẻ nhất ở mức $0.00049/resolved ticket, giảm khoảng 94%. Eval 81,8% thấp hơn sàn 90% và giảm 10,2 điểm phần trăm so với baseline 92%, vượt mức giảm tối đa 2 điểm. Chỉ cascade ngưỡng 0,6 qua đủ năm điều kiện.
2. Giữ một replica nóng với model đã nạp để xử lý traffic nền. Chỉ scale các replica phụ về 0 và làm nóng trước khung giờ cao điểm. Kịch bản hiện tại có p95 TTFT 8.900 ms và p95 latency 9.400 ms. Sau khi đổi cấu hình, đo lại theo SLO 800 ms TTFT và 4.000 ms latency, đồng thời kiểm tra phần tiết kiệm sau chi phí giữ replica nóng.
3. Gate kiểm tra một đề xuất giảm cost. Đặt order ID lên đầu làm cost per resolved ticket tăng từ $0.00819 lên $0.00910 (11%) vì ít prefix được tái sử dụng. Ứng viên vì vậy nhận `no_savings` dù eval và latency đạt yêu cầu.
4. Chạy gate trong CI cho thay đổi router hoặc cấu hình cache có tác động tới cost, rồi chạy lại với dữ liệu canary trước khi rollout toàn bộ. Quyền override thuộc chủ dịch vụ và người phụ trách độ tin cậy, với lý do, thời hạn và điều kiện rollback ghi trong thay đổi.
