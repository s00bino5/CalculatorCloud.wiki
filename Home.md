# ASCII 기반 계산 프로토콜 

이 프로토콜은 클라이언트(Client)와 서버(Server) 간 통신을 위한 간단한 ASCII 기반 응용 계층 프로토콜입니다.  
네 가지 기본 산술 연산(`ADD`, `SUB`, `MUL`, `DIV`)을 지원합니다.

---

## 1. 요청 형식 (Client -> Server)

REQUEST CALC
Operation: ADD
Operand1: 10
Operand2: 20

- `REQUEST CALC` : 클라이언트의 계산 요청 시작 줄  
- `Operation` : 수행할 연산 종류 (예: ADD, SUB, MUL, DIV)  
- `Operand1` : 첫 번째 피연산자 (예: 10)  
- `Operand2` : 두 번째 피연산자 (예: 20)  

---

## 2. 응답 형식 (Server -> Client)

### ✅ 성공 응답

RESPONSE OK
Result: 30

- `RESPONSE OK` : 요청 성공 표시  
- `Result` : 계산 결과값  

### ❌ 오류 응답

RESPONSE ERROR
Type: DivideByZero
Message: Cannot divide by zero

- `RESPONSE ERROR` : 요청 실패 표시  
- `Type` : 오류 유형 (예: DivideByZero, InvalidOperation 등)  
- `Message` : 구체적인 오류 설명  

---

## 3. 에러 유형 정의

| Type               | 설명                          |
|-------------------|-------------------------------|
| `DivideByZero`     | 0으로 나누기 시도             |
| `InvalidOperation` | 지원되지 않는 연산             |
| `InvalidArguments` | 피연산자 수나 형식이 잘못된 경우 |
| `SyntaxError`      | 메시지 포맷이 잘못된 경우       |

---

## 4. 프로토콜 처리 흐름

1. 클라이언트가 명령을 작성하여 서버로 전송  
2. 서버가 요청을 읽어 파싱 (ClientHandler 클래스에서 수행)  
3. 서버가 연산 수행 후 응답 메시지 생성  
4. 클라이언트가 결과를 수신하고 화면에 출력  

---



