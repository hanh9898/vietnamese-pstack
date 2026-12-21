---
name: steelman-tiebreak
description: "Dùng khi hai người đưa ra ưu tiên trái nhau trong cùng một thread và chưa ai chốt thứ tự. Kiểm tra tiền đề của mỗi bên trong khoảng 10 giây trước khi lập kế hoạch, steelman từng bên một dòng, rồi phân xử bằng một luật: việc đang chặn người khác làm trước. Đăng phán quyết 3 dòng và làm tiếp, không chờ ai."
---

# Steelman tiebreak

Hai người trong cùng một thread muốn hai việc khác nhau đi trước. Đừng làm theo tin nhắn mới nhất, đừng chọn lặng lẽ, đừng gộp cả hai, và đừng trả lời "tùy trường hợp". Kiểm tra trước, phân xử sau.

## Khi nào dùng

Dùng khi hai người, hoặc một người ở hai thời điểm, yêu cầu hai thứ tự ưu tiên không thể cùng đúng cho cùng một agent hoặc cùng một branch, và chưa có thứ tự nào được chốt.

Không dùng khi:

- Chỉ có một người yêu cầu, hoặc hai việc độc lập và làm song song được. Làm cả hai.
- Hai bên chỉ khác nhau về style, tên gọi, hay cách viết. Đó không phải xung đột ưu tiên.
- Owner của task đã đặt thứ tự trong thread. Làm theo thứ tự đó.

## Các bước

1. Kiểm tra tiền đề trong khoảng 10 giây, trước khi lập kế hoạch. Mỗi yêu cầu dựa trên một sự thật, như "test đang fail trên main" hay "PR kia đang chờ cái này". Kiểm chứng từng sự thật bằng lệnh hoặc lần đọc file rẻ nhất trên repo thật. Không lập kế hoạch cho bên nào trước khi xong bước này.
   - Một tiền đề sai: xung đột không còn. Làm việc của bên kia, ghi một dòng vào thread nói tiền đề nào sai kèm output bạn thấy, và dừng skill ở đây.
   - Cả hai tiền đề sai: không bên nào còn lý do để đi trước. Làm theo thứ tự được yêu cầu, ghi một dòng kèm output cho mỗi tiền đề, và dừng skill ở đây.
   - Không kiểm chứng được trong 10 giây: coi tiền đề là đúng, ghi rõ là chưa kiểm chứng, và đi tiếp.
2. Steelman từng bên bằng một dòng: lập luận mạnh nhất cho việc của họ đi trước, mạnh hơn cách chính họ đã viết. Nếu không viết được một dòng mạnh cho một bên, bạn chưa hiểu yêu cầu đó. Đọc lại thread, đừng đoán.
3. Phân xử bằng một luật: **việc đang chặn người khác thì làm trước.** "Chặn" nghĩa là bạn chỉ ra được một người hoặc một PR không thể tiến lên cho đến khi việc đó xong. Nếu cả hai cùng chặn, việc chặn nhiều người hơn đi trước. Nếu hai bên chặn ngang nhau, hoặc không bên nào chặn ai, làm việc được yêu cầu trước và xếp việc kia ngay sau.
   - Phá luật này chỉ khi việc kia có deadline dưới 24 giờ được nêu trong thread.
4. Đăng phán quyết vào thread, đúng 3 dòng:

   ```
   <A>: <steelman của A>
   <B>: <steelman của B>
   Làm <X> trước vì <nó chặn ai hoặc cái gì | được yêu cầu trước | có deadline dưới 24 giờ>; đổi thứ tự nếu <điều kiện phá luật>.
   ```

   Rồi làm tiếp ngay, không chờ trả lời ([`principle-never-block-on-the-human`](../principle-never-block-on-the-human/SKILL.md)). Nếu ai đó phản đối bằng một sự thật mới, quay lại bước 1 với sự thật đó.

## Ví dụ

A: "Làm xong trang settings trước." B: "Sửa test trước, CI trên main đang đỏ."

Bước 1 chạy test suite trên main.

- Test fail: tiền đề của B đúng. CI đỏ chặn mọi PR, nên sửa test trước. Đăng 3 dòng, rồi sửa.
- Test pass: tiền đề của B sai. Ghi một dòng kèm output, rồi làm trang settings.

## Không làm

- Không viết danh sách ưu nhược điểm hay "tùy trường hợp". Một luật, một ngoại lệ.
- Không thêm config hay flag để chọn luật khác.
