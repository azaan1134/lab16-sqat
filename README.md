# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

- **Овог нэр:** С. Азжаргал
- **Оюутны код:** B232270052
- **GitHub:** azaan1134
- **Орчин:** Windows, cmd.exe

`results/versions.txt`:

```
openjdk version "17.0.20.1" 2026-08-18
OpenJDK Runtime Environment Temurin-17.0.20.1+1 (build 17.0.20.1+1)
OpenJDK 64-Bit Server VM Temurin-17.0.20.1+1 (build 17.0.20.1+1, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\Program Files\apache-maven-3.9.16
Java version: 17.0.20.1, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-17.0.20.101-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

Кино театрын тасалбарын үнийн логик (`TicketPricing`) — спецификаци Javadoc-д, хэрэгжүүлэлтэд нуугдсан алдаатай.

## Урсгал

1. **Тест дизайн** — [`test-design.md`](test-design.md): EP 6 + 6 анги, 8 зааг, 22 тестийн төлөвлөгөө. Тестээс ӨМНӨ тусдаа commit-оор орсон.
2. **Репо + CI** — `protect-main` ruleset (PR шаардлагатай, `build` check, force push хориотой), `results/direct-push-rejected.txt`.
3. **PR #1** — спецификациас тестүүд → улаан → алдаа бүрийг тусдаа commit-оор засах → ногоон.
4. **PR #2** — PIT mutation score, эцсийн README.

## Эхлэлийн байдал

`results/mvn-verify-start.txt`: 8 тест ногоон, `results/jacoco-start.csv`: LINE_MISSED = 0 (мөрийн хамралт 100%).
`results/pit-start.txt`: PIT-ийн эхлэлийн score. Хамралт 100% байсан ч код алдаатай байсан.

## PR #1 — тестүүд алдааг илчилнэ

`results/mvn-test-red.txt`: **Tests run: 30, Failures: 9** — 9 унасан тест, гэхдээ алдаа нь **3** (нэг алдаа хэд хэдэн тестийг унагаасан).

| Алдаа № | Мөр/код | Спецификаци юу гэдэг | Тест яаж барив | Төрөл |
|---|---|---|---|---|
| 1 | `basePrice`: `if (age <= 6) { return 0; }` | 0-5 нас үнэгүй, 6-17 нас 5000 | `basePriceAtBoundaries` `basePrice(6) = 5000`: `expected: <5000> but was: <0>`; мөн `finalPriceBySpec` `finalPrice(6, true, 9)`: `expected: <6000> but was: <0>` | Зааг (off-by-one, 5/6) |
| 2 | `basePrice`: `if (age > 65) { return 4000; }` | 65-120 нас 4000 | `basePriceAtBoundaries` `basePrice(65) = 4000`: `expected: <4000> but was: <10000>`; мөн `finalPrice(65, false, 10)`: `expected: <3400> but was: <8500>` | Зааг (`>` ба `>=`, 64/65) |
| 3 | `finalPrice`: `price = price + price / 20;` | weekend бол суурь үнэ дээр **20%** нэмэгдэл | `finalPriceBySpec` `finalPrice(30, true, 1)`: `expected: <12000> but was: <10500>`; мөн `(12, true, 1)`, `(70, true, 1)`, `(30, true, 10)`, `(70, true, 10)` | Тогтмол (`/20` = 5%, 20% биш) |

Засвар (зөвхөн `src/main`, алдаа бүрд нэг commit):

- Алдаа 1: `age <= 6` → `age <= 5`
- Алдаа 2: `age > 65` → `age >= 65`
- Алдаа 3: `price + price / 20` → `price + price * 20 / 100`

`results/mvn-verify-fixed.txt`: **Tests run: 30, Failures: 0**, `All coverage checks have been met`, `BUILD SUCCESS`. (PR #1-ийн үед `tee` PATH-д байгаагүй тул файл үүсээгүй байсныг PR #2-ын эхэнд ижил кодоор дахин үүсгэсэн.)

**Starter-ын 8 тест яагаад юу ч олоогүй вэ.** Бүгд ангийн ДУНДААС авсан утгууд (3, 12, 30, 70 нас) — алдаа 1 ба 2 зөвхөн зааг (6, 65) дээр илэрдэг. `weekendCostsMore` нь зөвхөн "их" гэдгийг шалгадаг сул assert: 10500 > 10000 үнэн тул 5% нэмэгдэл ч тестийг давсан.

## PR #2 — Mutation testing (PIT)

| Ажиллуулалт | Файл | Score |
|---|---|---|
| Эхлэл (алдаатай код, 8 тест) | `results/pit-start.txt` | Generated 31 mutations Killed 23 (**74%**) |
| PR #1-ийн дараа (засагдсан код, 30 тест) | `results/pit-before.txt` | Generated 32 mutations Killed 32 (**100%**) |
| PR #2 | `results/pit-after.txt` | Generated 32 mutations Killed 32 (**100%**) |

`pit-before.txt`-ийн мутаторын задаргаа: ConditionalsBoundary 7/7, RemoveConditional ORDER_IF 7/7, ORDER_ELSE 7/7,
EQUAL_IF 1/1, EQUAL_ELSE 1/1, Math 5/5, PrimitiveReturns 4/4. `SURVIVED 0`, `NO_COVERAGE 0`.

**Яагаад нэг ч амьд мутант үлдээгүй вэ.** PR #1-ийн тестүүдийг BVA-аар бичсэн тул мутант бүрийг "зааг дээр" барьдаг:

- **ConditionalsBoundary** (`<=` ↔ `<`, `>=` ↔ `>`): нөхцөл бүрийн хоёр талын утга тестлэгдсэн — 5/6, 17/18, 64/65, 120/121, -1/0, groupSize 0/1 ба 9/10. Жишээ нь `age >= 65`-ийг `age > 65` болговол `basePrice(65) = 4000` тест унана — яг алдаа 2 байсан зан төлөв.
- **RemoveConditional** (нөхцлийг үргэлж үнэн/худал болгох): анги бүрт яг утга шалгадаг тул салаа алга болмогц аль нэг анги буруу үнэ буцаана; exception-ий хамгаалалтыг `basePrice(-1)`, `basePrice(121)`, `finalPrice(…, 0)` барина.
- **Math** (`*` ↔ `/`, `+` ↔ `-`): `finalPriceBySpec` яг утгыг (12000, 10200, 4080 …) шалгадаг. Starter-ийн `weekendCostsMore` шиг "их байна" гэсэн сул assert байсан бол `+` → `-` л баригдаж, `/20` ба `*20/100`-ийн ялгааг ч барихгүй байсан.
- **PrimitiveReturns** (`return 0`): 0 буцаадаг ганц анги (0-5 нас) бусад ангиудын тестээр баригдана.

Тиймээс PR #2-т шинэ тест нэмээгүй: алах мутант үлдээгүй, нэмэх тест score-ыг өөрчлөхгүй. `pit-after.txt` нь ижил кодоор
дахин ажиллуулж тогтвортой байгааг баталсан нотолгоо.

## Дүгнэлт

Спецификацийн зааг утгын шинжилгээ (BVA) гурван алдааны хоёрыг шууд барьсан: `basePrice(6)` болон `basePrice(65)` нь `<=`/`<` ба `>`/`>=`-ийн нэг алхмын зөрүүг илрүүлсэн. Гурав дахь алдаа (`price / 20` = 5%) зааг биш тогтмолын алдаа байсан бөгөөд үүнийг EP-ийн амралтын өдрийн ангид яг утгыг (12000) assert хийснээр барьсан. Starter-ийн 8 тест юу ч олоогүй, учир нь бүгд ангийн дунд утгууд (3, 12, 30, 70 нас) байсан бөгөөд алдаанууд зөвхөн 6 ба 65 насны зааг дээр амьдардаг байв. Мөн `weekendCostsMore` "их байна" гэдгийг л шалгадаг тул 5%-ийн нэмэгдэл ч түүнийг давсан. Эхлэлд мөрийн хамралт 100% байсан ч PIT нь мутантуудын нэлээд хэсгийг амьд үлдээсэн нь хамралт зөвхөн мөр ажилласан эсэхийг, mutation score харин тест алдааг барих чадвартай эсэхийг хэмждэгийг харуулсан. Засвар ба зааг тестүүдийн дараа хамралт хэвээр 100% боловч mutation score 100% болсон нь ялгаа нь тестийн тоонд биш, assert-ийн хүч ба утгын сонголтод байгааг батлав. Тест дизайныг кодоос өмнө тусдаа commit-оор хийсэн нь хүлээгдэх утгыг кодоос биш спецификациас авахыг баталгаажуулсан. PR #1-ийн Checks-д тестүүд эхэлж улаан, засвар бүрийн дараа улаан → улаан → ногоон болсон түүх нь алдаа бүрийг тусад нь нотолж чадсан. Бодит ажилд энэ урсгалыг шинэ функц бүрт спецификациас EP/BVA хүснэгт гаргах, тестийг кодоос өмнө улаанаар PR-д оруулах, CI-ийн хамралтын хаалган дээр mutation score-ыг үе үе хэмжих байдлаар хэрэглэнэ.
