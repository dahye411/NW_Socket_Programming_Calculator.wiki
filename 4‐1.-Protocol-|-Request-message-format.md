## 📄 Request message format

✏️ Request message format : (연산 type) (피연산자1) (피연산자2)

| 수식 | Protocol message |
| ------------ | ------------- |
| 20 + 10 | ADD 20 10 |
| 20 - 10 | SUB 20 10 |
| 20 * 10 | MUL 20 10 |
| 20 / 10 | DIV 20 10 |
| 20 (지원하지 않는 연산자) 10 | OPER 20 10 |
| 인자가 3개가 아닌 경우 | ARG |

---