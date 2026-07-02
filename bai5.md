# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

## 1. Thiết kế luồng (What & Why)

### Input

- `orderAmount`: Tổng giá trị đơn hàng (long).
- `orderDate`: Ngày mua hàng (LocalDate).
- `customerRank`: Hạng khách hàng (`NORMAL`, `VIP`).

### Output

- Số điểm thưởng cuối cùng (int).

### Luật nghiệp vụ

- Cứ tiêu **100.000 VNĐ** được **1 điểm**.
- Nếu mua vào **Thứ 7 hoặc Chủ Nhật** thì **nhân đôi số điểm**.
- Nếu khách hàng **VIP** thì được **cộng thêm 20%** sau khi đã áp dụng các ưu đãi khác.
- Nếu `orderAmount < 0` thì báo lỗi.
- Nếu đơn hàng nhỏ hơn **100.000 VNĐ** thì được **0 điểm**.

### Workflow

```text
               Input
                  |
                  v
     +-------------------------+
     | orderAmount < 0 ?       |
     +-------------------------+
         |Yes            |No
         v               v
 IllegalArgumentException
                         |
                         v
      basePoints = orderAmount / 100000
                         |
                         v
        Có phải Thứ 7 hoặc Chủ Nhật?
               |Yes           |No
               v              v
      basePoints *= 2      Giữ nguyên
               |
               v
      customerRank == VIP ?
            |Yes        |No
            v           v
 basePoints += basePoints * 20%
            |
            v
     Trả về điểm thưởng
```

---

# 2. Mega Prompt

```text
Đóng vai AI Solution Architect đồng thời là Senior Java Developer trong dự án TechShop.

Mục tiêu:
Chuyển yêu cầu nghiệp vụ thành mã nguồn Java đạt chuẩn production.

Ngữ cảnh:
TechShop triển khai chức năng Loyalty Points với các Business Rule:

- Cứ mỗi 100.000 VNĐ được 1 điểm.
- Nếu mua vào Thứ 7 hoặc Chủ Nhật thì nhân đôi số điểm.
- Nếu khách hàng là VIP thì cộng thêm 20% sau khi đã áp dụng các ưu đãi khác.

Input:
- long orderAmount
- LocalDate orderDate
- CustomerRank customerRank

Output:
- int loyaltyPoints

Yêu cầu:
- Java 17.
- Tạo enum CustomerRank gồm NORMAL và VIP.
- Tạo class LoyaltyPointCalculator.
- Viết hàm:

calculatePoints(long orderAmount,
                LocalDate orderDate,
                CustomerRank customerRank)

Ràng buộc:
- orderAmount < 0 => IllegalArgumentException.
- orderDate == null => IllegalArgumentException.
- customerRank == null => IllegalArgumentException.
- Không dùng magic number.
- Viết Javadoc đầy đủ.
- Comment inline tại các đoạn Business Rule.
- Viết Unit Test bằng JUnit 5.

Test cần bao phủ:

1. Đơn hàng ngày thường.
2. Đơn hàng cuối tuần.
3. VIP ngày thường.
4. VIP cuối tuần.
5. Đơn hàng dưới 100.000.
6. Đơn hàng đúng 100.000.
7. orderAmount âm.
8. orderDate null.
9. customerRank null.

Định dạng đầu ra:

1. CustomerRank.java
2. LoyaltyPointCalculator.java
3. LoyaltyPointCalculatorTest.java
4. Giải thích ngắn các test case.
```

---

# 3. Text Log chạy thử với AI

## User

```text
Đóng vai AI Solution Architect đồng thời là Senior Java Developer trong dự án TechShop.

Mục tiêu:
Chuyển yêu cầu nghiệp vụ thành mã nguồn Java đạt chuẩn production.

Ngữ cảnh:
TechShop triển khai chức năng Loyalty Points.

Business Rule:
- Cứ 100.000 VNĐ được 1 điểm.
- Cuối tuần nhân đôi.
- VIP cộng thêm 20%.

Input:
orderAmount
orderDate
customerRank

Output:
Điểm thưởng.

Yêu cầu:
Sinh Java 17, Javadoc và Unit Test.
```

---

## AI

Đã tạo:

- CustomerRank.java
- LoyaltyPointCalculator.java
- LoyaltyPointCalculatorTest.java

Logic tính điểm:

```text
basePoints = orderAmount / 100000

Nếu cuối tuần
    basePoints *= 2

Nếu VIP
    basePoints += basePoints * 20%

return basePoints
```

Unit Test gồm:

- Test ngày thường.
- Test cuối tuần.
- Test VIP.
- Test VIP cuối tuần.
- Test đơn dưới 100.000.
- Test đúng 100.000.
- Test orderAmount âm.
- Test orderDate null.
- Test customerRank null.

Kết quả:

```text
Tests run: 9
Passed: 9
Failed: 0
```

---

# 4. Kết luận

Workflow trên sử dụng một Mega Prompt duy nhất với đầy đủ 5 thành phần:

- Vai trò (Role)
- Mục tiêu (Goal)
- Ngữ cảnh (Context)
- Ràng buộc (Constraints)
- Định dạng đầu ra (Output Format)

Nhờ đó AI có thể sinh đồng thời:

- Mã nguồn Java chuẩn.
- Javadoc.
- Comment nghiệp vụ.
- Unit Test bao phủ đầy đủ Happy Path và Edge Cases.

Quy trình này giúp giảm thời gian phát triển, tăng khả năng bảo trì và hạn chế sai lệch so với yêu cầu nghiệp vụ.