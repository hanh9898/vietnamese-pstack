### Eval

**Bạn chịu trách nhiệm thiết kế thí nghiệm: lập kế hoạch, ẩn thông tin để tránh thiên lệch, chạy thí nghiệm và tổng hợp kết quả.** Điều chỉnh quy mô thí nghiệm theo thay đổi: bỏ qua Eval đầy đủ với các bản sửa thuần cơ học và chỉ dùng những biện pháp kiểm soát có thể ảnh hưởng đến quyết định merge.

**Quy tắc bắt buộc về việc ẩn thông tin:**

- Không có `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, hoặc `arena` trong bất kỳ thư mục, file, hay prompt nào mà ứng viên nhìn thấy.
- Prompt cho ứng viên trông giống một yêu cầu tự nhiên của người dùng. Nêu mục tiêu, không nêu phần meta.
- Không có gợi ý khơi ra chuỗi. Đừng yêu cầu ứng viên liệt kê skill, nguyên tắc, hay file nào họ đã áp dụng. Hãy yêu cầu ghi chú thiết kế một cách chung chung và chấm việc tuân theo chuỗi từ hình dạng code, không từ tự báo cáo.
- Làm sạch tên thư mục và slug. Dùng những tên mang dáng dự án mà một người dùng có thể chọn.
- Đừng nói với ứng viên rằng có các ứng viên khác tồn tại.
- Giám khảo có thể biết mình đang chấm, nhưng chỉ xem kết quả gắn nhãn trung lập, không thấy tên model tạo ra từng kết quả.
- So sánh hai biến thể: một giám khảo chấm cả hai tập trong một lượt duy nhất trên một thang điểm, không biết mỗi tập đến từ đâu. Khi chấm theo cặp, đảo thứ tự A/B qua hai lượt để giảm thiên lệch vị trí; tính là hòa nếu đổi thứ tự làm đổi bên thắng. Kiểm tra xem bên thắng có chỉ đơn giản là viết dài hơn không.

**Các bước:**

1. **Đóng khung và đăng ký trước.** Trước khi chạy, chốt các biến thể, task, phép kiểm tra dùng để chấm, quy tắc loại trừ và ngưỡng chấp nhận biến thể. So sánh với một nhóm đối chứng giữ nguyên bản gốc, dùng cùng các cặp `(task, model)`. Thêm task đối chứng âm nếu thay đổi có thể kích hoạt nhầm hoặc làm phình công việc không liên quan. Với thay đổi nhiều phần, thử tập con nhỏ nhất hoặc lần lượt bỏ từng phần để phát hiện phần không có tác dụng. Định nghĩa trước các phép kiểm tra hành vi cho kết quả xác định. Chỉ viết rubric (3-6 tiêu chí cụ thể) cho những khía cạnh chủ quan cần giám khảo chấm. Không cho ứng viên thấy các phép kiểm tra hay rubric.
2. **Thiết lập các môi trường đã làm sạch.** Mỗi ứng viên một thư mục làm việc có sẵn biến thể. Đặt sẵn mọi context mà một task tự nhiên sẽ có: một bộ khung dự án, các skill mà ứng viên sẽ tự nhiên đọc.
3. **Viết prompt tự nhiên.** Thứ mà một người dùng sẽ gõ. Không rò rỉ điều đang được đo. Chạy thử bản gốc một lần trước khi mở rộng để tránh task quá dễ hoặc quá khó đến mức không phân biệt được các biến thể.
4. **Khởi chạy N ứng viên song song** trên các model khác nhau theo Phase B của skill **arena**. Mỗi ứng viên làm việc trong thư mục đã làm sạch của riêng nó. Dùng cùng một prompt trong mỗi cặp `(task, model)`. Khi dao động ngẫu nhiên có thể đảo ngược kết luận, chạy `k >= 2` lượt độc lập cho mỗi cặp, báo cáo độ phân tán hoặc `pass^k` và coi chênh lệch trong mức dao động là chưa đủ để kết luận. Chọn mức suy luận của từng subagent cho công việc, theo phần Subagent. Một agent chỉ điều phối, polling, hoặc đóng gói kết quả chạy trên `claude-opus-5-5-medium-fast`.
5. **Chấm bằng các phép kiểm tra hành vi trước, rồi khởi chạy một giám khảo để chấm kết quả đã ẩn danh** bằng một model thuộc nhà cung cấp khác với model của bạn, theo Phase C của skill **arena**. Bỏ qua giám khảo nếu các phép kiểm tra đã đủ để quyết định. Giám khảo chỉ nhận rubric cho phần chủ quan và kết quả gắn nhãn trung lập, không thấy tên model tạo ra từng kết quả.
6. **Kiểm chứng việc tuân thủ thiết kế và sự tách biệt giữa các nhóm từ transcript, không từ tự báo cáo.** Đọc transcript cục bộ của từng ứng viên trong thư mục `agent-transcripts/` của workspace đang hoạt động (system prompt nêu tên đường dẫn này). Đừng glob qua `~/.cursor/projects/*/`. Việc đó vượt ranh giới workspace và đọc các chat riêng tư từ những dự án không liên quan. Xem mỗi ứng viên thực sự đã mở những file nào: nhóm thử nghiệm phải mở đúng biến thể, còn nhóm đối chứng không được đọc các biến thể khác, lịch sử Git hay các lượt chạy khác. Chấm việc tuân theo chuỗi từ những file nó thật sự đã đọc cộng với hình dạng code, không bao giờ từ khẳng định của chính ứng viên. Nếu có lượt bỏ dở hoặc không tuân thủ, báo cáo kết quả theo nhóm được phân ban đầu, tính tất cả các lượt, trước khi trình bày riêng kết quả của các lượt tuân thủ.
7. **Tự đọc mọi output của ứng viên** từ đầu đến cuối. Nếu có giám khảo, so sánh với phán quyết của họ. Bất đồng nghĩa là một model đang thiên lệch hoặc rubric mơ hồ. Khi chất lượng phụ thuộc vào văn xuôi hoặc nhận định, đưa các cặp kết quả bản gốc và biến thể đã ẩn danh để người vận hành tự đánh giá. Tổng hợp.

**Câu trả lời:** biến thể đang được test, các phép kiểm tra và rubric, ghi chú theo từng ứng viên, phán quyết của giám khảo (nếu có), các cặp kết quả đã ẩn danh (khi văn xuôi hoặc nhận định ảnh hưởng đến chất lượng), bản tổng hợp của bạn và đề xuất chấp nhận, tinh giản hoặc loại bỏ biến thể.
