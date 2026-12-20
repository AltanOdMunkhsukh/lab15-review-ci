# PR #1-ийн AI review (feature/multiply-divide)

Reviewer: Claude (AI туслах). Өгсөн материал: PR #1-ийн diff (`Calculator.java`, `CalculatorTest.java`) ба `review-checklist.md`.
Олдвор бүрийг хүлээн зөвшөөрсөн/няцаасан авторын шийдвэр энд биш, PR-ын сэтгэгдлүүдэд бичигдэнэ.

| # | Мөр | Checklist-ийн чиглэл | Олдвор |
|---|-----|----------------------|--------|
| 1 | `Calculator.divide`: `return a / b;` | 1. Зөв байдал | `divide(Integer.MIN_VALUE, -1)` overflow болж чимээгүйхэн `Integer.MIN_VALUE` буцаана. Энэ хязгаарын утгад (BVA: хамгийн бага утга) тест ч, тайлбар ч алга. |
| 2 | `Calculator.multiply`: `return a * b;` | 1. Зөв байдал | `multiply(Integer.MAX_VALUE, 2)` ямар ч алдаагүйгээр `-2` болж эргэнэ. `Math.multiplyExact` ашиглавал оронд нь `ArithmeticException` шидэнэ. Наад зах нь энэ эргэлтийг тайлбарт бичих хэрэгтэй. |
| 3 | `CalculatorTest.divideTruncatesTowardZero` | 2. Тестүүд | Сайн: 0 руу таслахыг баталгаажуулж байна (-7 / 2 == -3, -4 биш). Мөн `divide(7, -2) == -3`, `divide(0, 5) == 0`-ийг хязгаарын утга болгон нэмж болно. |
| 4 | `CalculatorTest.divideByZeroThrows` | 2. Тестүүд | Сайн: `assertThrows` ашиглаж, мессежийг нь шалгасан. Зөвхөн эерэг хуваагдагчаар туршсан; `divide(0, 0)` нь шалгалт ямар ч тооцооноос өмнө ажилладгийг баталгаажуулна. |
| 5 | `Calculator.divide`-ийн exception-ий төрөл | 5. Дизайн | 0-д хуваахад Java-д `ArithmeticException` шидэх нь заншил; `IllegalArgumentException` арай бага хэрэглэгддэг. |
| 6 | `Calculator.multiply`-ийн Javadoc | 3. Уншигдах байдал | Javadoc-д `@throws` таг алга. |
| 7 | PR бүхэлдээ | 6. Процесс | PR жижиг (~50 мөр өөрчлөгдсөн), commit-ын мессеж `feat:` дүрмийг дагасан. Асуудалгүй. |

## Ангилах тэмдэглэл

- #5 нь лабын шаардлагатай зөрчилдөнө: удирдамж `IllegalArgumentException("0-д хуваах боломжгүй")`-г тодорхой шаарддаг. Энэ үндэслэлээр няцаах магадлалтай.
- #6 нь худал дохио: `multiply` юу ч шиддэггүй тул `@throws`-оор тайлбарлах зүйлгүй.
- #1, #2 нь Java-гийн `int` арифметикийн бодит зан төлөв; засах, тайлбарт бичих эсвэл хамрах хүрээнээс гадуур гэж няцаах нь авторын шийдвэр.
