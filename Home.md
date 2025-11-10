#  프로토콜 정의 (Protocol Definition) – Calculator in the Cloud

이 프로젝트는 **클라이언트(Client)** 와 **서버(Server)** 간 통신을 위한  
간단한 **ASCII 기반 응용 계층 프로토콜(application-layer protocol)** 을 정의한다.  
이 프로토콜은 네 가지 기본 산술 연산(`ADD`, `SUB`, `MUL`, `DIV`)을 지원한다.

---

##  1. 요청 형식 (Request Format, Client → Server)

```text
REQUEST CALC
Operation: <operation>
Operand1: <number>
Operand2: <number>
```

---

##  2. 클라이언트 → 서버 (Request Format)

클라이언트는 사용자가 입력한 산술 연산 요청을 서버로 전송한다.

```text
REQUEST CALC
Operation: <operation>
Operand1: <number>
Operand2: <number>