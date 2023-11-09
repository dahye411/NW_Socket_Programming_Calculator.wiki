## 📄 Response message format

✏️ Response message format: (정답 type) (계산 결과) or (에러 type) (에러 의미)

| 수식 | Protocol message | Client 출력 결과 |
| ------------------ | ------------------- | ------------------- |
| 20 + 10 = 30 | ANS 30 | Answer: 30 |
| 20 / 0 | ERRDIV Division error | Error message: divided by zero |
| 20 (지원하지 않는 연산자) 10 | ERROPER Operation error | Error message: invalid operation|
| 인자가 3개가 아닌 경우 | ERRARG Argument error | Error message: too many arguments |
---