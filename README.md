# Лаб 15 — Git workflow, PR review, CI

**Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест  
**Оюутан:** С. Эрдэнэтунгалаг  
**Оюутны код:** B232270157  
**Ажиллах хэлбэр:** Solo

## 1. Төслийн тухай

Энэ лабораторийн ажлаар Git branch, Pull Request, Code Review болон GitHub Actions CI ашиглан энгийн тооны машины төслийг хөгжүүлэв.

Төсөл Java 17 болон Maven ашигладаг.

## 2. Орчны мэдээлэл

### Java version

```text
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment Temurin-17.0.21.1+2
OpenJDK 64-Bit Server VM Temurin-17.0.21.1+2
```

### Maven version

```text
Apache Maven 3.9.10
Maven home: C:\Program Files\Apache\Maven\apache-maven-3.9.10
Java version: 17.0.21.1, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-17.0.21.10002-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64"
```

## 3. CI шалгалтууд

Төслийн CI нь дараах гурван шалгалттай.

1. **Checkstyle** — кодын хэв маягийг шалгана.
2. **Surefire** — JUnit тестүүдийг ажиллуулна.
3. **JaCoCo** — мөрийн хамралт 80%-иас багагүй байхыг шалгана.

Локал орчинд дараах командаар шалгасан.

```bash
mvn -B verify
```

Эхний шалгалтын үр дүн:

- Checkstyle: 0 violations
- Tests run: 4
- JaCoCo: All coverage checks have been met
- BUILD SUCCESS

Нотолгоо: `results/baseline.txt`

## 4. Branch protection

GitHub repository-ийн `main` branch-д Ruleset тохируулсан.

- Pull Request ашиглан өөрчлөлт оруулах шаардлагатай.
- Solo ажиллаж байгаа тул required approvals: 0.
- Force push-ийг хориглосон.
- Bypass list хоосон.

Main branch руу шууд push хийхийг туршихад GitHub дараах алдааг буцаасан.

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
! [remote rejected] main -> main (push declined due to repository rule violations)
```

Нотолгоо: `results/direct-push-rejected.txt`

## 5. PR #1 — Multiply болон Divide

**Pull Request:** [PR #1: Add multiply and divide operations](https://github.com/tungaa0111/lab15/pull/1)

`feature/multiply-divide` branch дээр дараах өөрчлөлтүүдийг хийсэн.

- `multiply()` метод нэмсэн.
- `divide()` метод нэмсэн.
- 0-ээр хуваах үед `IllegalArgumentException` шиддэг болгосон.
- Үржүүлэх болон хуваах үйлдлүүдийн unit test нэмсэн.

### Тестийн үр дүн

- Нийт 10 тест ажилласан.
- Алдаа: 0
- Checkstyle: 0 violations
- JaCoCo: Coverage checks passed
- GitHub Actions `build`: Succeeded

Нотолгоо: `results/pr1-verify.txt`

### Code Review-ийн олдвор

| № | Илрүүлсэн асуудал | Зохицуулалт |
|---|---|---|
| 1 | `multiply()` методод Integer overflow үүсэх боломжтой | `Math.multiplyExact()` ашиглах саналыг цаашдын сайжруулалтад тэмдэглэсэн |
| 2 | `divide()` методод `Integer.MIN_VALUE / -1` онцгой тохиолдол байна | Энэ тохиолдлыг шалгаж, цаашид тусгайлан зохицуулах боломжтой гэж тэмдэглэсэн |

Хоёр inline comment нийтэлж, тус бүрд нь хариу бичсэн. Solo review тул өөртөө Approval өгөөгүй.

AI code review-ийн тэмдэглэл: `review-ai.md`

## 6. PR #2 — Хувь тооцох үйлдэл

**Pull Request:** [PR #2: Хувь тооцох үйлдэл нэмэх](https://github.com/tungaa0111/lab15/pull/2)

`feature/percent` branch дээр `percentOf()` метод болон түүнд зориулсан unit test-үүдийг нэмсэн.

### Checkstyle-ийн эхний шалгалт

Эхний хувилбарт зориуд кодын хэв маягийн алдаа оруулсан.

- MethodName: 1 зөрчил
- NeedBraces: 1 зөрчил
- WhitespaceAround: 4 зөрчил
- Нийт: 6 зөрчил
- Үр дүн: BUILD FAILURE

**JaCoCo яагаад эхний шалгалтаар ажиллаагүй вэ?**

Checkstyle нь Maven-ийн `validate` үе шатанд ажилладаг. Эхний шалгалтаар Checkstyle-ийн 6 зөрчил илэрч, Maven-ийн build энэ үе шатанд амжилтгүй болсон. Иймээс Maven-ийн дараагийн үе шатуудад ажиллах JaCoCo coverage шалгалт эхлээгүй. Харин Checkstyle-ийн алдаануудыг зассаны дараа JaCoCo ажиллаж, мөрийн хамралт 70% байгааг илрүүлсэн.

Нотолгоо: `results/pr2-1-checkstyle.txt`

### Checkstyle засварласны дараах шалгалт

Кодын хэв маягийн зөрчлүүдийг засаж, тест нэмэхээс өмнө дахин шалгасан.

- Checkstyle: 0 violations
- Tests run: 10
- JaCoCo line coverage: 0.70 буюу 70%
- Шаардлага: 80%
- Үр дүн: BUILD FAILURE

JaCoCo-ийн хамралт 80%-д хүрээгүй тул шалгалт амжилтгүй болсон.

Нотолгоо: `results/pr2-2-coverage.txt`

### Тест нэмсний дараах шалгалт

`percentOf()` методын үндсэн тооцоолол, бутархай харьцаа болон хуваагч 0 байх нөхцөлийг шалгах 3 тест нэмсэн.

- Checkstyle: 0 violations
- Tests run: 13
- Failures: 0
- Errors: 0
- JaCoCo: All coverage checks have been met
- BUILD SUCCESS
- GitHub Actions `build`: Succeeded

Нотолгоо: `results/pr2-3-green.txt`

### Code Review

Хоёр inline comment үлдээж, тус бүрд нь хариу бичсэн.

1. Хуваагч 0 үед 0 буцаах нөхцөлийг шаардлагатай нийцэж байгаа эсэхээр шалгасан.
2. Сөрөг тооны оролтод зориулсан нэмэлт тест оруулах саналыг тэмдэглэсэн.

Хоёр conversation-ийг Resolve хийсэн. Solo ажилласан тул Approval өгөөгүй.

PR #2 амжилттай merge хийгдсэн.

## 7. Ажлын урсгал

Энэ лабораторийн ажлаар дараах Git workflow ашигласан.

```text
main
  |
feature branch
  |
Commit
  |
Push
  |
Pull Request
  |
Code Review
  |
CI Check
  |
Merge
```

## 8. Дүгнэлт

Энэ лабораторийн ажлаар Git branch болон Pull Request ашиглан хөгжүүлэлтийн ажлыг зохион байгуулж сурсан. Main branch руу шууд push хийхийг GitHub Ruleset хориглож байгааг туршиж баталгаажуулсан. PR #1 дээр multiply болон divide үйлдлүүдийг нэмсэн. PR #2 дээр percentOf() методыг хэрэгжүүлж, эхлээд зориудын Checkstyle алдаа, дараа нь JaCoCo coverage-ийн шаардлага хангаагүй нөхцөлийг шалгасан. Нэмэлт тестүүд бичсэний дараа нийт 13 тест амжилттай ажиллаж, CI шалгалт BUILD SUCCESS болсон. Хоёр Pull Request дээр Code Review хийж, inline comment болон хариултуудыг ашигласан. Эцэст нь хоёр PR-ийг main branch руу амжилттай merge хийж, Git workflow болон CI-ийн ач холбогдлыг ойлгож авсан.