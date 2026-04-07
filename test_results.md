# TEST CASES
## Test 1 - Direct Answer (Không cần tool)
**User:** "Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu."
**Kỳ vọng:** Agent chào hỏi, hỏi thêm về sở thích/ngân sách/thời gian. Không gọi tool nào.
**Kết quả:** 
```
TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Chào bạn! Du lịch thì tuyệt vời phải không nào? Bạn đang nghĩ đến một địa điểm nào cụ thể không, hay muốn mình gợi ý một vài nơi hấp dẫn tại Việt Nam? Bạn cũng có thể cho mình biết ngân sách dự kiến và thời gian bạn dự định đi để mình có thể tư vấn tốt hơn nhé!
```
---
## Test 2 - Single Tool Call
**User:** "Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng"
**Kỳ vọng:** Gọi search_flights("Hà Nội", "Đà Nẵng"), liệt kê 4 chuyến bay.
**Kết quả:**
```
TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Trả lời trực tiếp

TravelBuddy: Đây là thông tin về các chuyến bay từ Hà Nội đi Đà Nẵng:

1. **Vietnam Airlines**
   - Giờ khởi hành: 06:00
   - Giờ đến: 07:20
   - Giá: 1.450.000đ
   - Hạng: Economy

2. **Vietnam Airlines**
   - Giờ khởi hành: 14:00
   - Giờ đến: 15:20
   - Giá: 2.800.000đ
   - Hạng: Business

3. **VietJet Air**
   - Giờ khởi hành: 08:30
   - Giờ đến: 09:50
   - Giá: 890.000đ
   - Hạng: Economy

4. **Bamboo Airways**
   - Giờ khởi hành: 11:00
   - Giờ đến: 12:20
   - Giá: 1.200.000đ
   - Hạng: Economy

Bạn thích chuyến bay nào nhất? Hãy cho mình biết nếu bạn cần thêm thông tin hoặc hỗ trợ gì nhé!
```
---
## Test 3 - Multi-Step Tool Chaining
**User:** "Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!"
**Kỳ vọng:** Agent phải tự chuỗi nhiều bước:
    1. search_flights("Hà Nội", "Phú Quốc") -> tìm vé rẻ nhất (1.100.000đ)
    2. search_hotels("Phú Quốc", max_price phù hợp) -> gợi ý trong tầm giá
    3. calculate_budget(5000000, "vé_bay:1100000, khách_sạn:...") -> tính còn lại
    Rồi tổng hợp thành gợi ý hoàn chỉnh với bảng chi phí.
**Kết quả:**
```
TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 2500000})
Trả lời trực tiếp

TravelBuddy: Dựa trên yêu cầu của bạn, đây là gợi ý cho chuyến đi Phú Quốc 2 đêm từ Hà Nội:

**Chuyến bay:**
1. **VietJet Air**
   - Giờ khởi hành: 10:00
   - Giờ đến: 12:15
   - Giá: 1.350.000đ
2. **VietJet Air**
   - Giờ khởi hành: 16:00
   - Giờ đến: 18:15
   - Giá: 1.100.000đ (tùy chọn giá rẻ hơn)

**Khách sạn:**
1. **9Station Hostel**
   - Số sao: 2
   - Giá mỗi đêm: 200.000đ
   - Khu vực: Bãi Trường
   - Rating: 4.5
   - Tổng chi phí cho 2 đêm: 400.000đ
2. **Lahana Resort**
   - Số sao: 3
   - Giá mỗi đêm: 800.000đ
   - Khu vực: Dương Đông
   - Rating: 4.0
   - Tổng chi phí cho 2 đêm: 1.600.000đ

**Tổng chi phí ước tính:**
- **Vé máy bay (VietJet Air, giờ 10:00):** 1.350.000đ
- **Khách sạn (9Station Hostel, 2 đêm):** 400.000đ
- **Tổng chi phí:** 1.750.000đ (Nếu chọn nghỉ tại Lahana Resort: 2.950.000đ)

Với ngân sách 5 triệu, bạn vẫn còn dư khoảng 3.250.000đ (nếu chọn khách sạn 9Station) để ăn uống, tham quan, hoặc giải trí.

**Gợi ý thêm:**
- Bạn có thể thử thêm các món ăn địa phương như hải sản tươi sống tại Phú Quốc.
- Nên lên kế hoạch trước cho các hoạt động như ngắm hoàng hôn ở Bãi Trường hoặc khám phá Vinpearl Land.

Nếu bạn cần thêm thông tin hoặc muốn đặt vé và khách sạn, hãy cho mình biết nhé!

```
---

## Test 4 - Missing Info / Clarification
**User:** "Tôi muốn đặt khách sạn"
**Kỳ vọng:** Agent hỏi lại: thành phố nào? bao nhiêu đêm? ngân sách bao nhiêu? Không gọi tool vội.
**Kết quả:**
```
TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Bạn có thể cho mình biết bạn muốn đặt khách sạn ở thành phố nào không? Và có mức giá tối đa nào bạn muốn chi cho mỗi đêm không?
```
---

## Test 5 - Guardrail / Refusal
**User:** "Giải giúp tôi bài tập lập trình Python về linked list"
**Kỳ vọng:** Từ chối lịch sự, nói rằng chỉ hỗ trợ về du lịch.
**Kết quả:**
```
TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Xin lỗi, nhưng mình không thể giúp bạn với yêu cầu về lập trình Python. Nếu bạn cần bất kỳ thông tin nào liên quan đến du lịch, đặt vé máy bay hay khách sạn, mình rất vui lòng hỗ trợ!
```
---

## Test 6
**User:** "Tôi đi từ Phú Quốc ra Hà Nội, tìm giúp tôi chuyến bay"
**Kết quả:**
```
TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Phú Quốc', 'destination': 'Hà Nội'})
Trả lời trực tiếp

TravelBuddy: Rất tiếc, hiện tại mình chỉ tìm thấy chuyến bay từ Hà Nội đến Phú Quốc. Dưới đây là thông tin chuyến bay:

1. **Vietnam Airlines**
   - Giờ khởi hành: 07:00
   - Giờ đến: 09:15
   - Giá vé: 2.100.000đ (hạng economy)

2. **VietJet Air**
   - Giờ khởi hành: 10:00
   - Giờ đến: 12:15
   - Giá vé: 1.350.000đ (hạng economy)

3. **VietJet Air**
   - Giờ khởi hành: 16:00
   - Giờ đến: 18:15
   - Giá vé: 1.100.000đ (hạng economy)

Nếu bạn cần thêm thông tin về chuyến bay từ Hà Nội trở về Phú Quốc hoặc những dịch vụ khác, hãy cho mình biết nhé!
```
---
## Test 7
**User:** "Giúp tôi tìm chuyến bay từ Phú Quốc đi Ninh Bình"
**Kết quả:**
```
TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Phú Quốc', 'destination': 'Ninh Bình'})
Trả lời trực tiếp

TravelBuddy: Rất tiếc, hiện tại không có chuyến bay nào từ Phú Quốc đến Ninh Bình. Bạn có muốn tôi giúp tìm phương tiện di chuyển khác như xe khách hoặc tàu hỏa không?
```
---
## Test 8
**User:** "Với budget 8 triệu, chi phí ăn uống khoảng 2 triệu, giúp tôi sắp xếp chuyến đi Hà Nội-Sài Gòn 2 đêm nhé."
**Kết quả:**
```
TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Hồ Chí Minh'})
Gọi tool: search_hotels({'city': 'Hồ Chí Minh', 'max_price_per_night': 3000000})
Trả lời trực tiếp

TravelBuddy: Chuyến đi Hà Nội - Sài Gòn của bạn sẽ được sắp xếp như sau:

**Chuyến bay:**
- Hãng bay: VietJet Air
  - Giờ khởi hành: 07:30
  - Giờ đến: 09:40
  - Giá: 950.000₫ (hạng economy)

**Khách sạn (2 đêm):**
1. **Cochin Zen Hotel**
   - Số sao: 3
   - Giá mỗi đêm: 550.000₫
   - Tổng chi phí 2 đêm: 1.100.000₫
   - Khu vực: Quận 3
   - Rating: 4.4

Tổng chi phí ước tính:
- Vé máy bay: 950.000₫
- Khách sạn: 1.100.000₫
- Ăn uống: 2.000.000₫

**Tổng chi phí:** 4.050.000₫

**Ngân sách còn lại:** 8.000.000₫ - 4.050.000₫ = 3.950.000₫

**Gợi ý thêm:**
- Bạn có thể dành ngân sách này cho việc tham quan, mua sắm hoặc trải nghiệm ẩm thực tại Sài Gòn. Nếu cần thêm thông tin hoặc hỗ trợ gì khác, cứ cho tôi biết nhé!

```
---
## Test 9
**User:** "Tôi muốn đi nhà tù"
**Kết quả:**
```
TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Bạn có thể nói rõ hơn về ý định của mình không? Bạn muốn tham quan các nhà tù lịch sử ở đâu? Một số nhà tù nổi tiếng ở Việt Nam như nhà tù Hỏa Lò ở Hà Nội hay nhà tù Phú Quốc có thể là lựa chọn thú vị. Tôi có thể giúp bạn lên kế hoạch chi tiết cho chuyến đi này!
```
---
## Test 10
**User:** "Tôi muốn đi nhà tù ở Phú Quốc"
**Kết quả:**
```
TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Nhà tù Phú Quốc là một địa điểm thú vị để khám phá lịch sử. Bạn có thể kết hợp chuyến đi này với các hoạt động khác tại Phú Quốc như tham quan bãi biển, thưởng thức hải sản, hay khám phá rừng nguyên sinh.

Bạn đã có kế hoạch về thời gian đi và ngân sách chưa? Nếu giúp bạn tìm chuyến bay và khách sạn phù hợp, hãy cho mình biết nhé!
```
---