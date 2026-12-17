# AI Code Review — PR #1

## Шалгасан файлууд
- `src/main/java/mn/edu/must/sqat/Calculator.java`
- `src/test/java/mn/edu/must/sqat/CalculatorTest.java`

## Review-ийн илрүүлсэн зүйлс

### 1. multiply() методын Integer overflow
- Байршил: `Calculator.java`
- Асуудал: Үржвэрийн үр дүн `int` төрлийн хязгаараас давахад буруу үр дүн гарах боломжтой.
- Санал: Overflow-ийг илрүүлэхийн тулд `Math.multiplyExact()` ашиглах боломжийг авч үзэх.

### 2. divide() методын Integer overflow
- Байршил: `Calculator.java`
- Асуудал: `Integer.MIN_VALUE / -1` үйлдэл нь `int` төрлийн хязгаараас давж, хүлээгдээгүй үр дүн гаргана.
- Санал: Энэ онцгой тохиолдлыг тусгайлан шалгах.

## Тестийн шалгалт
- Нийт 10 unit test шалгасан.
- Эерэг, сөрөг, тэг болон хуваалтын тохиолдлуудыг хамарсан.
- Тэгээр хуваах үеийн алдааг `assertThrows` ашиглан шалгасан.

## Дүгнэлт
Код Checkstyle, unit test, JaCoCo болон GitHub Actions CI шалгалтуудыг амжилттай давсан. Review хийх явцад бүхэл тооны хязгаартай холбоотой хоёр онцгой тохиолдол илэрсэн. Эдгээрийг цаашид сайжруулах боломжтой.