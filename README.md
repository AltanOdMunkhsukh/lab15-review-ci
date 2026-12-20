# Лаб 15 — Git workflow, PR review, CI
- Овог нэр: М.Алтан-Од
- Оюутны код: B222270023
- GitHub: https://github.com/AltanOdMunkhsukh/lab15-review-ci
- Хувилбар: ганцаарчилсан (хамтрагчгүй, Required approvals = 0, өөрийн review + AI review)

## Орчны хувилбарууд (results/versions.txt)

~~~
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-26.04.1-Ubuntu, mixed mode, sharing)
[1mApache Maven 3.9.12[m
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.18.58.1-microsoft-standard-wsl2", arch: "amd64", family: "unix"
~~~

## Хэсэг 1: Хамгаалагдсан main

Ruleset `protect-main` (Settings → Rules → Rulesets):

- Target: default branch (`main`), Enforcement: Active
- Require a pull request before merging (Required approvals: 0)
- Require status checks to pass: `build`, Require branches to be up to date
- Block force pushes, Restrict deletions
- Bypass list: хоосон

main руу шууд push хийхэд татгалзсан мөрүүд (`results/direct-push-rejected.txt`):

~~~
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Required status check "build" is expected.
remote: - Changes must be made through a pull request.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
~~~

Тэмдэглэл: анхны туршилтыг ruleset идэвхжүүлэхээс өмнө хийсэн тул `e8510d2 test: direct push to main` commit main-д орсон. Ruleset асаасны дараа дахин туршихад дээрх байдлаар татгалзсан; README-ийн "test" мөрийг PR #1-ээр устгасан. Force push хийгээгүй.

## Хэсэг 2-3: PR #1 — multiply, divide

PR: https://github.com/AltanOdMunkhsukh/lab15-review-ci/pull/1

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|--------|----------------------|---------------|
| `divide`: `Integer.MIN_VALUE / -1` overflow (inline, Calculator.java:35) | 1. Зөв байдал | Няцаасан: Java int-ийн стандарт зан төлөв, add/subtract ч overflow шалгадаггүй, PR-ын хүрээнээс гадуур |
| `divide(0, 5)`, `divide(7, -2)` тест алга (inline, CalculatorTest.java) | 2. Тестүүд | Зассан: 2 тест нэмсэн (commit "test: add divide boundary cases from review") |
| AI #2: `multiply` overflow | 1. Зөв байдал | Няцаасан: дээрхтэй ижил үндэслэл |
| AI #4: `divide(0, 0)` тест | 2. Тестүүд | Няцаасан: `b == 0` шалгалт эхэнд тул `divideByZeroThrows` хамарна |
| AI #5: `ArithmeticException` ашиглах | 5. Дизайн | Няцаасан: лабын шаардлага `IllegalArgumentException` |
| AI #6: `multiply`-д `@throws` | 3. Уншигдах байдал | Худал дохио: `multiply` юу ч шиддэггүй |

AI review бүтнээрээ `review-ai.md`-д.

## Хэсэг 4: PR #2 — улаан → улаан → ногоон

PR: https://github.com/AltanOdMunkhsukh/lab15-review-ci/pull/2

1-р commit (`feat: percent (deliberately bad)`) — Checkstyle улаан (`results/pr2-1-checkstyle.txt`):

~~~
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[38,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[39,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[40,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[40,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[40,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[40,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations.
~~~

2-р commit (`style: fix checkstyle violations in percentOf`) — JaCoCo улаан (`results/pr2-2-coverage.txt`):

~~~
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
~~~

3-р commit (`test: cover percentOf including b == 0`) — ногоон (`results/pr2-3-green.txt`):

~~~
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
~~~

Эхний логт JaCoCo яагаад гараагүй вэ: Checkstyle-ийн `check` goal нь Maven-ий default lifecycle-ийн хамгийн эхний `validate` үе шатад холбогдсон. Тэнд build унахад дараагийн `compile`, `test` (Surefire), `verify` (JaCoCo-гийн `report`, `check`) үе шатууд огт ажиллаагүй. Хэв маяг засагдсаны дараа л build `verify` хүрч хамралтыг шалгасан: `percentOf`-ийн тестгүй 3 мөр нэмэгдэхэд 7/10 = 0.70 < 0.80 болсон.

## Дүгнэлт

Энэ лабораторийн ажлаар Git workflow, Pull Request review болон CI шалгалтын үйл явцыг хэрэгжүүлж, кодын чанарыг хянах үндсэн аргуудтай танилцлаа.

Review хийх явцад Java-ийн int overflow болон дутуу хязгаарын утгын тест зэрэг CI өөрөө илрүүлж чадахгүй асуудлуудыг олж илрүүлсэн бол CI нь Checkstyle-ийн 6 алдаа болон JaCoCo-ийн 0.70 кодын хамралтыг автоматаар илрүүлсэн. Учир нь эхний асуудлууд нь тестийн үр дүн ногоон байсан ч логик болон тестийн хамрах хүрээг хүнээр нягтлах шаардлагатай байсан бол CI хэв маягийн зөрчил, хамралтын босгыг автоматаар шалгасан.

Жижиг хэмжээний PR ашиглах зарчим үр дүнтэй байсан гэж үзэж байна. PR #1-ийн өөрчлөлтүүдийг шалгах, саналд хариу өгөх, засвар оруулахад хялбар байсан бөгөөд засварыг нэг commit-оор хийх боломжтой байлаа.

Энэ процессыг курсын төслүүддээ ашиглана гэж бодож байна. Учир нь PR review нь кодын логик болон шаардлагад нийцэж байгаа эсэхийг шалгахад, CI нь хэв маяг, тест болон кодын хамралтын асуудлыг автоматаар илрүүлэхэд тусална.

Pull Request review хийхдээ олдвор бүрийг шууд зөвшөөрөх бус, тухайн төслийн шаардлага, кодын хэрэгжилт болон хамрах хүрээтэй харьцуулан үнэлэх нь чухал болохыг ойлголоо.