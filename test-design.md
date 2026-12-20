# Лаб 16 — Тест дизайны хүснэгт (Хэсэг 1)

Тест БИЧИХЭЭС ӨМНӨ энэ хүснэгтийг бөглө. Спецификаци — TicketPricing.java-гийн Javadoc.

## 1\. Equivalence partitioning — ангиуд

basePrice(age)-ийн оролтын огторгуйг ангиудад хуваа (эхний хоёрыг жишээ болгож бөглөв):

|№|Анги|Муж|Хүлээгдэх үр дүн|
|-|-|-|-|
|E1|Хүчингүй доод|age < 0|IllegalArgumentException|
|E2|Багачууд|0 <= age <= 5|0|
|E3|Хүүхэд|6 ≤ age ≤ 17|5000|
|E4|Том хүн|18 ≤ age ≤ 64|10000|
|E5|Ахмад|65 ≤ age ≤ 120|4000|
|E6|Хүчингүй дээд|age > 120|IllegalArgumentException|

finalPrice-ийн нэмэлт хэмжигдэхүүнүүд (weekend, groupSize) мөн адил:

|№|Анги|Муж/утга|Хүлээгдэх нөлөө|
|-|-|-|-|
|F1|Ажлын өдөр|weekend = false|Нэмэгдэлгүй|
|F2|Амралтын өдөр|weekend = true|20% нэмэгдэл|
|F3|Хүчингүй бүлэг|groupSize ≤ 0|IllegalArgumentException|
|F4|Жижиг бүлэг|1 ≤ groupSize ≤ 9|Хөнгөлөлтгүй|
|F5|Том бүлэг|groupSize ≥ 10|15% хөнгөлөлт|

## 

## 2\. Boundary value analysis — зааг утгууд

Анги бүрийн ЗААГ ба түүний хоёр талын утгуудыг жагсаа (жишээ: E1/E2-ийн зааг = -1, 0):

|Зааг|Тестлэх утгууд|Яагаад|
|-|-|-|
|-1 / 0|-1, 0|Хүчингүй/багачуудын зааг|
|5 / 6|4, 5, 6, 7|Багачууд / хүүхэд|
|17 / 18|16, 17, 18, 19|Хүүхэд / том хүн|
|64 / 65|63, 64, 65, 66|Том хүн / ахмад|
|120 / 121|119, 120, 121|Ахмад / хүчингүй|
|groupSize 0 / 1|-1, 0, 1, 2|Хүчингүй / хүчинтэй|
|groupSize 9 / 10|8, 9, 10, 11|Хөнгөлөлтгүй / хөнгөлөлттэй|



## 3\. Тестийн төлөвлөгөө

Мөр бүр нэг JUnit тест болно:

|ID|Дуудлага|Хүлээгдэх үр дүн|EP/BVA эх|
|-|-|-|-|
|T1|basePrice(-1)|IllegalArgumentException|E1|
|T2|basePrice(0)|0|E2|
|T3|basePrice(5)|0|E2 зааг|
|T4|basePrice(6)|5000|E3 зааг|
|T5|basePrice(1)|0|E2 зааг|
|T6|basePrice(4)|0|E2 зааг|
|T7|basePrice(7)|5000|E3 зааг|
|T8|basePrice(16)|5000|E3 зааг|
|T9|basePrice(17)|5000|E3 зааг|
|T10|basePrice(18)|10000|E4 зааг|
|T11|basePrice(19)|10000|E4 зааг|
|T12|basePrice(63)|10000|E4 зааг|
|T13|basePrice(64)|10000|E4 зааг|
|T14|basePrice(65)|4000|E5 зааг|
|T15|basePrice(66)|4000|E5 зааг|
|T16|basePrice(119)|4000|E5 зааг|
|T17|basePrice(120)|4000|E5 зааг|
|T18|basePrice(121)|IllegalArgumentException|E6 зааг|
|T19|finalPrice(18, false, -1)|IllegalArgumentException|F3 |
|T20|finalPrice(18, false, 0)|IllegalArgumentException|F3 зааг|
|T21|finalPrice(18, false, 1)|10000|F1, F4|
|T22|finalPrice(18, false, 2)|10000|F4 зааг|
|T23|finalPrice(18, false, 8)|10000|F4 зааг|
|T24|finalPrice(18, false, 9)|10000|F4 зааг|
|T25|finalPrice(18, false, 10)|8500|F5 зааг|
|T26|finalPrice(18, false, 11)|8500|F5 зааг|
|T27|finalPrice(18, true, 9)|12000|F2, F4|
|T28|finalPrice(18, true, 10)|10200|F2, F5|
|T29|finalPrice(5, true, 10)|0|E2, F2, F5|
|T30|finalPrice(-1, false, 1)|IllegalArgumentException|E1|
|T31|finalPrice(121, false, 1)|IllegalArgumentException|E6|





АНХААР: хүлээгдэх үр дүнг СПЕЦИФИКАЦИАС тооц — кодоос БИШ!
Код спецификациас зөрвөл тест улаан гарна — энэ бол алдаа олдлоо гэсэн үг (Лаб 14-ийн сургамж).

