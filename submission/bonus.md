# Bonus: đêm giả có thay được đêm thật không?

| Mô hình | mAP50 toàn test | mAP50 tối | recall tối | recall người tối |
|---|---|---|---|---|
| A (D19-v1) | 0.297 | 0.296 | 0.334 | 0.294 |
| B (v1 + 27 khung pool) | 0.304 | 0.313 | 0.347 | 0.299 |
| C (v1 + 27 khung đêm giả) | 0.293 | 0.300 | 0.343 | 0.303 |

Trên lát tối, C hơn A 0,009 về recall người (B hơn A 0,005), cả hai đều dưới ngưỡng 0,02 đã khóa cho B. C hơn B 0,004 về recall người nhưng thấp hơn B về mAP50 tối (0,300 so với 0,313) và mAP50 toàn test (0,293 so với 0,304). Đây là một seed, lát tối chỉ có 42 khung từ 10 phiên và khoảng tin cậy recall người của A, B rất rộng (khoảng 0,17-0,43), nên các chênh lệch này chưa đủ để kết luận đêm giả thay được đêm thật. Đêm giả chỉ làm tối đều, ám xanh và thêm nhiễu; nó không có đèn đường, đèn xe, quầng chói hay bóng đổ cục bộ như ảnh đêm thật, cũng không thêm địa điểm hay đối tượng mới. Nó có thể là phương án bổ sung rẻ (không tốn suất gán nhãn), còn muốn khẳng định cần nhiều phiên đêm thật độc lập hơn và nhiều seed.
