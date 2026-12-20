# Лабораторийн ажил №16
## Эцсийн нэгтгэсэн даалгавар

- Хичээл: F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест
- Оюутан: Оюунсүрэн Мөнхзолбоо
- Оюутны код: B210910878
- GitHub: Munkhzolboo-O
- Огноо: 2026.12.20
- Гүйцэтгэлийн хэлбэр: Ганцаарчилсан

## 1. Ажлын зорилго

Өмнөх лабораторийн ажлуудаар судалсан EP, BVA,
JUnit, code coverage, mutation testing, Git workflow,
code review болон CI шалгалтыг нэг төсөл дээр хэрэгжүүлэх.

TicketPricing классын спецификацид үндэслэн тест
зохиож, нуугдмал алдааг илрүүлэн засварлах.

## 2. Ажлын орчин

```text
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
[1mApache Maven 3.8.7[m
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.18.58.1-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

### Анхны шалгалтын үр дүн

| Үзүүлэлт | Үр дүн |
|---|---:|
| JUnit тест | 8 |
| Failures | 0 |
| Errors | 0 |
| Line coverage | 100% (18/18) |
| Branch coverage | 93.75% (15/16) |
| Generated mutations | 31 |
| Killed mutations | 23 |
| Mutation score | 74% |
| Устгагдаагүй mutation | 8 |

Анхны 8 тест бүгд амжилттай болсон боловч
TicketPricing класст алдаанууд байсан.
Мөрийн хамралт 100% байсан ч тестийн чанар
хангалтгүй байгааг PIT шинжилгээ харуулсан.

Нотолгоо:
- [Анхны build](results/mvn-verify-start.txt)
- [JaCoCo CSV](results/jacoco-start.csv)
- [Анхны PIT үр дүн](results/pit-start.txt)

## 3. Хэсэг 1 — Тестийн дизайн

Тест бичихээс өмнө TicketPricing классын
Javadoc спецификацийг судалж EP болон BVA
аргаар тестийн төлөвлөгөө боловсруулсан.

Тестийн дизайн: [test-design.md](test-design.md)

Дизайны commit: 41e4b02

### Equivalence Partitioning (EP)

| Насны ангилал | Хүлээгдэж буй үнэ |
|---|---:|
| Нас 0-ээс бага | IllegalArgumentException |
| 0–5 | 0 |
| 6–17 | 5000 |
| 18–64 | 10000 |
| 65–120 | 4000 |
| Нас 120-оос их | IllegalArgumentException |

Нэмэлт нөхцөл:

- Ажлын өдөр: Үндсэн үнээр тооцно.
- Амралтын өдөр: 20%-ийн нэмэгдэлтэй.
- Бүлгийн хэмжээ 1-ээс бага: IllegalArgumentException.
- Бүлгийн хэмжээ 1–9: Хөнгөлөлтгүй.
- Бүлгийн хэмжээ 10 болон түүнээс их: 15%-ийн хөнгөлөлттэй.
- Хөнгөлөлтийг амралтын өдрийн нэмэгдлийн дараа тооцно.

### Boundary Value Analysis (BVA)

| Зааг | Шалгасан утгууд |
|---|---|
| Нас -1/0 | -1, 0, 1 |
| Нас 5/6 | 4, 5, 6, 7 |
| Нас 17/18 | 16, 17, 18, 19 |
| Нас 64/65 | 63, 64, 65, 66 |
| Нас 120/121 | 119, 120, 121 |
| Бүлгийн хэмжээ 0/1 | -1, 0, 1, 2 |
| Бүлгийн хэмжээ 9/10 | 8, 9, 10, 11 |

Анхны 8 тестийг хэвээр хадгалж, төлөвлөгөөний
дагуу 31 нэмэлт тестийн тохиолдлыг хэрэгжүүлсэн.

## 4. Хэсэг 2 — Git workflow ба branch protection

GitHub дээр public lab16-sqat репозитор үүсгэсэн.

| Тохиргоо | Утга |
|---|---|
| Ruleset | Protect main |
| Target branch | main |
| Enforcement | Active |
| Require pull request | Enabled |
| Required approvals | 0 |
| Required status check | build |
| Require branches to be up to date | Enabled |
| Block force pushes | Enabled |
| Restrict deletions | Enabled |
| Bypass list | Empty |

Main салбар руу шууд push хийхэд GitHub
дараах алдааг өгч өөрчлөлтийг хүлээн аваагүй.

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
```

Нотолгоо: [direct-push-rejected.txt](results/direct-push-rejected.txt)

## 5. Хэсэг 3 — PR #1: Алдаа илрүүлэх ба засварлах

PR: https://github.com/Munkhzolboo-O/lab16-sqat/pull/1

Branch: feature/spec-tests

### Тест нэмсний дараах үр дүн

ParameterizedTest болон CsvSource ашиглан
насны зааг, буруу оролт, амралтын өдрийн нэмэгдэл,
бүлгийн хөнгөлөлтийн нөхцөлүүдийг шалгасан.

```text
Tests run: 39, Failures: 4, Errors: 0, Skipped: 0
BUILD FAILURE
```

Нийт 39 тестээс 35 нь амжилттай болж,
4 тест амжилтгүй болсон.

Дөрвөн тестийн алдаа нь эх кодын гурван
өөр байрлал дахь алдаанаас үүссэн.

### Илрүүлсэн алдааны хүснэгт

Мөрийн дугаар нь TicketPricing.java файлын
засвар хийхээс өмнөх хувилбарын мөр юм.

| Алдаа | Мөр ба буруу код | Спецификаци | Барьсан тест ба бодит үр дүн | Төрөл |
|---|---|---|---|---|
| BUG-01 | 36: `if (age <= 6)` | 0–5 нас үнэгүй, 6–17 нас 5000 | basePriceAtBoundaries, age=6: `expected: <5000> but was: <0>` | Заагийн алдаа |
| BUG-02 | 42: `if (age > 65)` | 65–120 нас 4000 | basePriceAtBoundaries, age=65: `expected: <4000> but was: <10000>` | Заагийн алдаа |
| BUG-03 | 55: `price = price + price / 20;` | Амралтын өдөр 20% нэмэгдэнэ | finalPriceAtBoundaries, age=18, weekend=true, groupSize=9: `expected: <12000> but was: <10500>` | Тооцооллын алдаа |
| BUG-03 давтан илэрсэн | 55: Ижил буруу тооцоолол | Нэмэгдлийн дараа 15% хөнгөлнө | finalPriceAtBoundaries, age=18, weekend=true, groupSize=10: `expected: <10200> but was: <8925>` | Нэг алдааны нэмэлт илрэл |

Нотолгоо: [mvn-test-red.txt](results/mvn-test-red.txt)

### Алдааны засвар

BUG-01 — Хүүхдийн насны зааг:

```java
if (age <= 5)
```

BUG-02 — Ахмад настны насны зааг:

```java
if (age >= 65)
```

BUG-03 — Амралтын өдрийн нэмэгдэл:

```java
price = price + price * 20 / 100;
```

Тестийн хүлээгдэж буй утгыг өөрчлөхгүйгээр
эх кодын алдааг тусдаа commit-уудаар зассан.

### Commit-ийн дараалал

| Commit | Агуулга |
|---|---|
| 41e4b02 | EP болон BVA тестийн дизайн |
| 1eac90d | Алдааг илрүүлэх тестүүд |
| cd4aa63 | BUG-01 засвар |
| 57e2322 | BUG-02 засвар |
| 329cb79 | BUG-03 засвар |
| 9a9cc9f | Амжилттай build-ийн нотолгоо |

### Засварын дараах үр дүн

```text
Tests run: 39, Failures: 0, Errors: 0, Skipped: 0
All coverage checks have been met.
BUILD SUCCESS
```

GitHub CI улаанаас ногоон болсон.

Нотолгоо: [mvn-verify-fixed.txt](results/mvn-verify-fixed.txt)

## 6. Code review

PR #1-ийг review-checklist.md файлын дагуу
завсарласны дараа дахин шалгасан.

| Олдвор | Checklist-ийн чиглэл | Шийдвэр |
|---|---|---|
| @ParameterizedTest annotation-ийн догол мөр зөрүүтэй | Readability | Зөвшөөрч, догол мөрийг зассан. |
| Хүүхэд болон ахмад настны нэмэгдэл, хөнгөлөлтийг хамтад нь шалгах тест дутуу | Tests | Зөвшөөрч, хоёр нэмэлт тестийн тохиолдол оруулсан. |

Нэмэлт тестүүд:

| Нас | Амралтын өдөр | Бүлгийн хэмжээ | Хүлээгдэж буй үнэ |
|---|---|---:|---:|
| 6 | true | 10 | 5100 |
| 65 | true | 10 | 4080 |

Хүүхдийн үнэ: 5000 * 1.20 * 0.85 = 5100

Ахмад настны үнэ: 4000 * 1.20 * 0.85 = 4080

Review-ийн дараах үр дүн:

```text
Tests run: 41, Failures: 0, Errors: 0, Skipped: 0
All coverage checks have been met.
BUILD SUCCESS
```

PR #1-ийг ногоон CI-тайгаар merge хийсэн.

Нотолгоо:
- [Review checklist](review-checklist.md)
- [Review build](results/mvn-verify-review.txt)

## 7. Хэсэг 4 — PR #2: Mutation testing

PR: https://github.com/Munkhzolboo-O/lab16-sqat/pull/2

Branch: feature/mutation

PIT mutation testing-ийг дараах командаар ажиллуулсан.

```bash
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage
```

### Mutation testing-ийн үр дүн

| Үзүүлэлт | Starter | Before | After |
|---|---:|---:|---:|
| Generated mutations | 31 | 32 | 32 |
| Killed mutations | 23 | 32 | 32 |
| Устгагдаагүй mutation | 8 | 0 | 0 |
| Mutation score | 74% | 100% | 100% |
| Line coverage | 100% | 100% | 100% |
| JUnit тест | 8 | 41 | 41 |

### PIT Before

```text
Line Coverage (for mutated classes only): 18/18 (100%)
Generated 32 mutations Killed 32 (100%)
Mutations with no coverage 0. Test strength 100%
BUILD SUCCESS
```

### PIT After

```text
Generated 32 mutations Killed 32 (100%)
BUILD SUCCESS
```

### Мутантуудыг илрүүлсэн тайлбар

EP болон BVA аргаар нэмсэн тестүүд насны
заагийн нөхцөл өөрчлөгдөх, үнийн буруу утга
буцаах, арифметик үйлдэл өөрчлөгдөх зэрэг
мутацийг илрүүлэхэд тусалсан.

Насны 5/6, 17/18, 64/65 заагийн тестүүд
нөхцөлийн оператор өөрчлөгдөхөд алдааг илрүүлнэ.
Үнийн яг утгыг шалгасан тестүүд арифметик
үйлдлийн өөрчлөлтийг илрүүлнэ.
Буруу оролтын тестүүд exception нөхцөлийг шалгана.

PR #1-ийн засвар болон review-ийн дараах
41 тест нь PIT-ийн үүсгэсэн 32 мутантыг бүгдийг
илрүүлсэн тул PR #2 дээр нэмэлт тест бичих
шаардлага гараагүй.

Иймээс тестүүдийг өөрчлөхгүйгээр PIT шинжилгээг
дахин ажиллуулж 100%-ийн үр дүнг баталгаажуулсан.

Анхны mutation score 74% байсан бол эцсийн
үзүүлэлт 100% болж, тайланд харуулсан хувиар
26 нэгж хувиар өссөн.

100% mutation score нь PIT-ийн үүсгэсэн бүх
мутантыг илрүүлсэн гэсэн үг бөгөөд программ
бүх боломжит алдаанаас ангид гэсэн баталгаа биш.

Нотолгоо:
- [pit-start.txt](results/pit-start.txt)
- [pit-before.txt](results/pit-before.txt)
- [pit-after.txt](results/pit-after.txt)

PR #2-ыг ногоон CI-тайгаар merge хийсэн.

## 8. Нэгдсэн үр дүн

| Үе шат | Тестийн тоо | Failures | Үр дүн |
|---|---:|---:|---|
| Starter | 8 | 0 | PASS |
| EP/BVA тест нэмсэн | 39 | 4 | FAIL |
| Гурван алдаа зассан | 39 | 0 | PASS |
| Code review-ийн дараа | 41 | 0 | PASS |
| Mutation testing | 41 | 0 | PASS |

## 9. Төслийг ажиллуулах

Java 17 болон Maven шаардлагатай.

```bash
git clone https://github.com/Munkhzolboo-O/lab16-sqat.git
cd lab16-sqat
mvn -B clean verify
```

Mutation testing:

```bash
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage
```

Хүлээгдэж буй үр дүн:

- Checkstyle: 0 зөрчил
- JUnit: 41 тест амжилттай
- JaCoCo: Хамралтын шаардлага хангасан
- PIT: 32/32 mutation killed (100%)
- BUILD SUCCESS

## 10. Дүгнэлт

Энэхүү лабораторийн ажлаар өмнөх лабораториудад
судалсан тестийн аргуудыг нэг төсөл дээр хэрэгжүүлсэн.
EP арга нь оролтын утгуудыг ангилж, ангилал бүрийн
хүлээгдэж буй үр дүнг тодорхойлоход тусалсан.
BVA арга нь 6 болон 65 насны зааг дээрх хоёр
алдааг илрүүлэхэд үр дүнтэй байсан.
Амралтын өдрийн үнийг яг утгаар нь шалгасан тест
20%-ийн оронд 5% нэмэгдүүлж байсан алдааг илрүүлсэн.
Анхны 8 тест нь заагийн утгууд болон үнийн нарийн
тооцооллыг хангалттай шалгаагүй учраас алдааг олоогүй.
Мөрийн хамралт нь код ажилласан эсэхийг харуулдаг
бол mutation score нь өөрчлөлтийг тест илрүүлж
чадаж байгаа эсэхийг харуулдаг.
Нэмэлт тест болон засварын дараа mutation score
74%-аас 100% болж сайжирсан.
Code review болон CI шалгалт нь өөрчлөлтийн чанарыг
сайжруулж, алдаатай кодыг main салбарт нэгтгэхээс
сэргийлэхэд тусалсан.
Цаашид бодит төсөл дээр спецификацид суурилсан
тестийг эхэлж боловсруулан, Git workflow болон
автомат CI шалгалттай хослуулж ашиглана.
