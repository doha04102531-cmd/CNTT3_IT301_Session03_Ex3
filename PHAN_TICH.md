# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---                  |---|---|
| reverse_code("ABC") | "A"  +  reverse_code("BC")     |"ABC" |
| reverse_code("BC") | "B"  +  reverse_code("C")     |"BC" |
| reverse_code("C") | "C"  +  reverse_code("")     |"C" |
| reverse_code("") |             |"" |

**Kết quả không đổi do đặt 'code[0]' nên sau khi chạy hết quay lại thì cái ký tự lại xếp ở vị trí ban đầu**

Cách sửa phần ghép:

``` return reverse_code(code[1:]) + code[0]



## 2. Chạy tay is_symmetric("7887")

| Lời gọi       | Chuỗi | Ghi chú |
|---            |---|---|
| 1 | "7887"    |len == 4, chạy tiếp so sánh đầu và cuối 7 = 7, còn is_symmetric("88")  |
| 2 | "88"    |len == 2, so sánh 8 = 8, còn is_symmetric(") |
| 3 | ""    |len == 0, vẫn thoải mãi điều kiện chạy đến  if code[0] != code[-1]:, thì lúc này số đầu và số cuối không tồn tại |

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm
-Vì sau bước so sánh đầu và cuối 1 = 1, gọi is_symmetric("2") có len = 1 nên đúng điều kiện dừng, vì vậy nó không giảm xuống chuỗi rỗng
-Thử thêm một mã độ dài lẻ: VD "123" thì xét đầu và cuối đã không giống nhau nên sai luôn

## 4. Cơ sở mới; kiểm tra với "", "11", "12"
-Với "", len("") == 0 <= 1 nên đúng
-Với "11", 1 == 1 nên đúng
-Với "12", 1 != 2 nên sai

## 5. Ba câu hỏi kiểm tra sau khi sửa
1. Điều kiện dừng của hàm: 
    + reverse_code(code) dừng khi code == "" , trả về ""
    + is_symmetric(code) dừng khi len(code) <= 1 , trả về đúng hoặc khi đầu và cuối khác nhau thì trả về sai

2. Mỗi bước đệ quy thu nhỏ bài toán
    + reverse_code(code) cắt bỏ 1 ký tự đầu giảm độ dài chuỗi đi 1
    
## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự
-Với reverse_code(code) (dài k ký tự):
    + Mỗi lần gọi giảm độ dài đi 1 cho đến khi len == 0, tổng cộng k + 1 lời gọi (tính cả lần gọi ban đầu và lần gọi với "").
    + Với mã dài 5.000 ký tự: gọi 5.001 lần.

-Với is_symmetric(code) (dài k ký tự):
    Mỗi lần gọi giảm độ dài đi 2. Trong trường hợp xấu nhất (chuỗi đối xứng):
    k lẻ: gọi (k + 1) // 2 lần.
    k chẵn: gọi k // 2 + 1 lần.
    Với mã đối xứng dài 5.000 ký tự: gọi 5000 // 2 + 1 = 2.501 lần (nếu không đối xứng sớm thì ít hơn).
