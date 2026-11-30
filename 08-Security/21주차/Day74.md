# 2026.11.30 시스템 보안 및 어셈블리어 실습

## 1. 학습 목표

- C언어와 어셈블리어의 관계 이해
- CPU의 산술 연산 및 비교 연산 이해
- 조건부 점프 명령어의 동작 원리 이해
- 조건문 및 반복문의 저수준 실행 구조 이해
- 프로그램 실행 인자(argc, argv) 이해
- 시스템 명령어 실행 및 메모리 탐색 원리 이해
- 시스템 보안 및 리버싱을 위한 기초 지식 습득

---

## 2. 어셈블리어 기본 개념

어셈블리어(Assembly Language)는 CPU의 기계어 명령을
사람이 이해할 수 있는 기호와 명령어로 표현한 저수준 언어이다.

C언어로 작성한 프로그램은 컴파일 과정을 거쳐
CPU가 실행할 수 있는 기계어로 변환된다.

### 프로그램 변환 과정

C 소스 코드(.c)
    ↓ 컴파일
어셈블리어(.s)
    ↓ 어셈블
오브젝트 파일(.o)
    ↓ 링크
실행 파일
    ↓
CPU 실행

### 주요 실습 명령어

| 명령어 | 설명 |
|---|---|
| gcc -S 파일.c | 어셈블리어 코드 생성 |
| gcc -o 파일 파일.c | 실행 파일 생성 |
| gdb 파일 | GDB 디버거 실행 |
| disassemble main | main 함수의 어셈블리어 확인 |
| info registers | 레지스터 상태 확인 |
| break main | main 함수에 중단점 설정 |
| run | 프로그램 실행 |
| stepi | 기계어 명령어 단위 실행 |
| nexti | 함수 호출 내부에 진입하지 않고 다음 명령어 실행 |

※ 위 명령어는 관련 복습용 명령어이다.

---

## 3. 주요 레지스터

32비트 x86 환경 기준

| 레지스터 | 주요 역할 |
|---|---|
| EAX | 산술 연산 및 함수 반환값 |
| EBX | 범용 데이터 저장 |
| ECX | 범용 데이터 및 반복 연산 |
| EDX | 범용 데이터 및 곱셈·나눗셈 보조 |
| ESP | 현재 스택의 최상단 주소 |
| EBP | 일반적인 스택 프레임의 기준 주소 |
| EIP | 다음에 실행할 명령어 주소 |
| EFLAGS | 연산 결과 및 CPU 상태 저장 |

### 주요 플래그

| 플래그 | 설명 |
|---|---|
| ZF(Zero Flag) | 연산 결과가 0인지 확인 |
| SF(Sign Flag) | 연산 결과의 부호 확인 |
| OF(Overflow Flag) | 부호 있는 연산의 오버플로우 확인 |
| CF(Carry Flag) | 자리올림 또는 빌림 발생 여부 확인 |

조건부 점프 명령어는 이러한 플래그를 참고하여
프로그램의 실행 흐름을 변경한다.

---

## 4. 산술 연산 명령어

### 4-1. ADD (덧셈)

실습 파일: 404p_add_c.txt

```c
int num1 = 6;
int num2 = 2;
int num3;

num3 = num1 + num2;
```

- 두 값을 더하는 명령어
- 연산 결과: 8

어셈블리어 예시(AT&T 문법):

```asm
movl $6, %eax
addl $2, %eax
```

EAX = 8

### 4-2. SUB (뺄셈)

실습 파일: 407p_sub_c.txt

```c
int num1 = 6;
int num2 = 2;
int num3;

num3 = num1 - num2;
```

- 두 값의 차이를 계산하는 명령어
- 연산 결과: 4

```asm
movl $6, %eax
subl $2, %eax
```

EAX = 4

### 4-3. IMUL (곱셈)

실습 파일: 410p_imul_c.txt

```c
int num1 = 6;
int num2 = 2;
int num3;

num3 = num1 * num2;
```

- 부호 있는 정수의 곱셈 명령어
- 연산 결과: 12

```asm
movl $6, %eax
imull $2, %eax
```

EAX = 12

### 4-4. IDIV (나눗셈)

실습 파일: 413p_idiv_c.txt

```c
int num1 = 7;
int num2 = 2;
int num3;

num3 = num1 / num2;
```

- 부호 있는 정수의 나눗셈 명령어
- 정수형 나눗셈 결과: 3
- 나머지: 1

```asm
movl $7, %eax
cltd
movl $2, %ecx
idivl %ecx
```

32비트 IDIV 연산 결과:

- EAX: 몫(3)
- EDX: 나머지(1)

cltd는 EAX의 부호를 EDX까지 확장하는 명령어이다.

### 산술 연산 핵심 정리

| 명령어 | 연산 | 결과 |
|---|---|---|
| ADD | 6 + 2 | 8 |
| SUB | 6 - 2 | 4 |
| IMUL | 6 * 2 | 12 |
| IDIV | 7 / 2 | 몫 3, 나머지 1 |

※ 실제 컴파일 결과에서는 최적화에 따라 다른 명령어가
사용되거나 연산 자체가 생략될 수 있다.

---

## 5. 비교 및 데이터 이동 명령어

### MOV

- 레지스터 또는 메모리 사이에서 데이터를 복사한다.

```asm
movl $6, %eax
```

EAX에 6을 저장한다.

### LEA

- 유효 주소(Effective Address)를 계산한다.
- 메모리의 실제 값을 읽는 것이 아니라 주소를 계산한다.
- 주소 계산 외에도 일부 산술 연산에 활용된다.

### CMP

- 두 값을 비교하는 명령어
- 내부적으로 뺄셈을 수행하여 플래그를 변경한다.
- 실제 뺄셈 결과는 피연산자에 저장하지 않는다.

```asm
cmpl $2, %eax
```

AT&T 문법 기준 EAX - 2를 계산하여 플래그를 설정한다.

### TEST

- 두 값의 비트 AND 연산을 수행한다.
- 결과를 저장하지 않고 플래그를 변경한다.
- 특정 값이 0인지 확인하는 용도로 자주 사용된다.

```asm
testl %eax, %eax
```

EAX가 0이면 ZF가 1로 설정된다.

---

## 6. 조건부 점프 명령어

### 주요 명령어

| 명령어 | 점프 조건 | 의미 |
|---|---|---|
| JMP | 무조건 | Jump |
| JE / JZ | 같음 / 결과가 0 | Jump if Equal / Zero |
| JNE / JNZ | 다름 / 결과가 0이 아님 | Jump if Not Equal / Not Zero |
| JLE | 작거나 같음 | Jump if Less or Equal |
| JGE | 크거나 같음 | Jump if Greater or Equal |
| JL | 작음 | Jump if Less |
| JG | 큼 | Jump if Greater |

※ JL, JG, JLE, JGE는 부호 있는 정수 비교 기준이다.

### 플래그에 따른 점프 조건

| 명령어 | 플래그 조건 |
|---|---|
| JE | ZF = 1 |
| JNE | ZF = 0 |
| JL | SF != OF |
| JG | ZF = 0 && SF = OF |
| JLE | ZF = 1 또는 SF != OF |
| JGE | SF = OF |

### 조건 분기 실행 흐름

값 비교(CMP)
    ↓
EFLAGS 상태 변경
    ↓
조건부 점프 명령어 실행
    ↓
조건 충족 → 지정된 위치로 이동
조건 불충족 → 다음 명령어 실행

---

## 7. 조건부 점프 실습

### 7-1. JE

실습 파일: 422p_je_c.txt

```c
int num1 = 6;
int num2 = 6;

if(num1 != num2) {
    printf("Do Not Jump\n");
} else {
    printf("Jump\n");
}
```

- 6과 6은 동일하다.
- if 조건이 거짓이므로 else 영역이 실행된다.
- 출력 결과: Jump

### 7-2. JNE

실습 파일: 427p_jne_c.txt

```c
int num1 = 6;
int num2 = 2;

if(num1 == num2) {
    printf("Do Not Jump\n");
} else {
    printf("Jump\n");
}
```

- 6과 2는 서로 다르다.
- 출력 결과: Jump

### 7-3. JLE

실습 파일: 432p_jle_c.txt

```c
int num1 = 2;
int num2 = 6;

if(num1 > num2) {
    printf("Do Not Jump\n");
} else {
    printf("Jump\n");
}
```

- 2는 6보다 작거나 같다.
- 출력 결과: Jump

### 7-4. JGE

실습 파일: 437p_jge_c.txt

```c
int num1 = 6;
int num2 = 2;

if(num1 < num2) {
    printf("Do Not Jump\n");
} else {
    printf("Jump\n");
}
```

- 6은 2보다 크거나 같다.
- 출력 결과: Jump

### 7-5. JL

실습 파일: 442p_jl_c.txt

```c
int num1 = 2;
int num2 = 6;

if(num1 >= num2) {
    printf("Do Not Jump\n");
} else {
    printf("Jump\n");
}
```

- 2는 6보다 작다.
- 출력 결과: Jump

### 7-6. JG

실습 파일: 447p_jg_c.txt

```c
int num1 = 6;
int num2 = 2;

if(num1 <= num2) {
    printf("Do Not Jump\n");
} else {
    printf("Jump\n");
}
```

- 6은 2보다 크다.
- 출력 결과: Jump

### 조건 분기 실습 결과

| 명령어 | 비교 대상 | C언어 if 조건 | 출력 |
|---|---|---|---|
| JE | 6, 6 | 6 != 6 | Jump |
| JNE | 6, 2 | 6 == 2 | Jump |
| JLE | 2, 6 | 2 > 6 | Jump |
| JGE | 6, 2 | 6 < 2 | Jump |
| JL | 2, 6 | 2 >= 6 | Jump |
| JG | 6, 2 | 6 <= 2 | Jump |

### 핵심 개념

C언어의 if 조건과 실제 어셈블리어의 점프 조건은
반대로 나타날 수 있다.

이는 컴파일러가 조건을 만족하지 않을 때
else 영역으로 이동하도록 구성할 수 있기 때문이다.

단, 실제 점프 명령어와 배치는 컴파일 환경에 따라 달라진다.

---

## 8. Switch 조건문

실습 파일: 454p_switch_c.txt

```c
#include <stdio.h>

int main()
{
    int num1 = 3;

    switch (num1) {
        case 1:
            printf("num1 is 1\n");
            break;

        case 2:
            printf("num1 is 2\n");
            break;

        case 3:
            printf("num1 is 3\n");
            break;

        default:
            printf("num1 is not 1,2,3\n");
            break;
    }

    return 0;
}
```

### 예상 실행 결과

```
num1 is 3
```

### 어셈블리어 관점

- CMP를 통한 값 비교
- JE 등의 조건부 점프
- JMP를 통한 실행 영역 이동
- break를 통한 switch 영역 탈출
- 조건이 많을 경우 Jump Table 사용 가능

Switch문은 여러 조건에 따라 프로그램의
실행 위치를 변경하는 제어문이다.

---

## 9. For 반복문

실습 파일: 462p_for_c.txt

```c
#include <stdio.h>

int main()
{
    int num1;

    for(num1 = 0; num1 < 5; num1++) {
        num1 = num1;
        printf("Loop Count = %d\n", num1);
    }

    return 0;
}
```

### 예상 실행 결과

```
Loop Count = 0
Loop Count = 1
Loop Count = 2
Loop Count = 3
Loop Count = 4
```

### 실행 구조

1. 변수 초기화
2. 반복 조건 비교
3. 조건 만족 시 반복문 내부 실행
4. 변수 증가
5. 조건 비교 위치로 이동
6. 조건 불충족 시 반복 종료

### 어셈블리어 관련 명령어

- MOV: 초기값 저장
- CMP: 반복 조건 비교
- ADD 또는 INC: 변수 증가
- JMP: 반복 위치로 이동
- JL, JGE 등의 조건부 점프: 반복 여부 판단

※ num1 = num1은 자기 자신을 대입하므로
실질적인 값의 변화가 없는 코드이다.

---

## 10. While 반복문

실습 파일: 468p_while_c.txt

```c
#include <stdio.h>

int main()
{
    int num1 = 0;

    while(num1 < 5) {
        printf("Loop Count = %d\n", num1);
        num1++;
    }

    return 0;
}
```

### 예상 실행 결과

```
Loop Count = 0
Loop Count = 1
Loop Count = 2
Loop Count = 3
Loop Count = 4
```

### For문과 While문의 차이

| 구분 | For | While |
|---|---|---|
| 초기화 | 반복문 선언부 | 일반적으로 반복문 외부 |
| 조건 검사 | 반복문 선언부 | 반복문 선언부 |
| 증감 연산 | 반복문 선언부 | 일반적으로 반복문 내부 |
| 주요 용도 | 횟수 중심 반복 | 조건 중심 반복 |

두 반복문 모두 CPU 관점에서는 비교, 연산,
조건부 점프 및 무조건 점프의 조합으로 구현된다.

---

## 11. 프로그램 실행 인자(argc, argv)

실습 파일: 474p_arg_c.txt

```c
#include <stdio.h>

int main(int argc, char* argv[])
{
    int i;

    printf("argc: %d\n", argc);

    for(i = 0; i < argc; i++)
        printf("argv[%d]: %s\n", i, argv[i]);

    return 0;
}
```

### 주요 개념

| 항목 | 설명 |
|---|---|
| argc | 프로그램에 전달된 인자의 개수 |
| argv | 전달된 인자 문자열의 포인터 배열 |
| argv[0] | 일반적으로 프로그램 실행 이름 |
| argv[1] | 첫 번째 사용자 입력 인자 |
| argv[2] | 두 번째 사용자 입력 인자 |

### 실행 예시

```bash
./arg hello security
```

### 예상 실행 결과

```
argc: 3
argv[0]: ./arg
argv[1]: hello
argv[2]: security
```

### 시스템 보안과의 연관성

- 프로그램의 외부 입력 처리 구조 이해
- 입력값 검증의 중요성 이해
- 문자열 및 포인터 처리 구조 이해
- 메모리 관련 취약점 분석을 위한 기초 지식

---

## 12. System 함수

실습 파일: 478p_date_c.txt

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    system("/bin/date");
    return 0;
}
```

### system() 함수

C언어 프로그램 내부에서 셸을 통해
외부 명령어를 실행할 수 있는 함수이다.

### 실행 흐름

C 프로그램 실행
    ↓
system() 함수 호출
    ↓
셸을 통한 /bin/date 명령어 실행
    ↓
현재 시스템 날짜 및 시간 출력

### 보안상 주의사항

- 외부 입력값을 검증하지 않고 system()에 전달하면
  OS Command Injection 취약점이 발생할 수 있다.
- 사용자 입력과 시스템 명령어를 분리해야 한다.
- 가능한 경우 셸을 거치지 않는 실행 방식을 고려한다.
- 최소 권한 원칙을 적용해야 한다.

### 기존 웹 보안 학습과의 연관성

기존 bWAPP에서 학습한 OS Command Injection은
웹 애플리케이션의 외부 입력이 안전하지 않은
시스템 명령 실행으로 이어지는 취약점이다.

이번 실습을 통해 프로그램 내부에서 시스템 명령어가
실행되는 기본 원리를 이해할 수 있다.

---

## 13. 메모리 내 문자열 탐색

실습 파일: 482p_shell_c.txt

### 실습 코드

해당 코드는 특정 메모리 주소에서 시작하여
memcmp() 함수로 "/bin/sh" 문자열을 탐색하는 예제이다.

### 주요 구성 요소

| 구성 요소 | 설명 |
|---|---|
| long shell | 탐색 시작 주소를 저장하는 변수 |
| void * | 특정 자료형으로 제한되지 않는 포인터 |
| memcmp() | 두 메모리 영역의 바이트 비교 |
| ++shell | 저장된 주소값을 1씩 증가 |
| %p | 포인터 주소 출력 형식 |
| /bin/sh | Unix/Linux 계열의 셸 경로 |

### memcmp() 함수

두 메모리 영역의 지정된 길이만큼 바이트를 비교한다.

```c
memcmp("hello", "hello", 5);
```

반환값:

- 0: 비교한 바이트가 동일
- 음수: 첫 번째 영역이 두 번째 영역보다 작음
- 양수: 첫 번째 영역이 두 번째 영역보다 큼

### 실습 코드의 동작 개념

- 특정 메모리 주소를 시작점으로 설정한다.
- 해당 위치의 메모리 내용과 대상 문자열을 비교한다.
- 문자열의 일치 여부를 판단한다.
- 일치하는 문자열의 메모리 주소를 확인한다.

"/bin/sh"는 문자 7개와 문자열 종료 문자(NULL)를
포함하여 총 8바이트이다.

### 주의사항

- 원본 코드에는 memcmp() 선언을 위한 string.h가 누락되어 있다.
- 고정된 메모리 주소는 실행 환경에 따라 유효하지 않을 수 있다.
- 접근할 수 없는 메모리를 읽으면 Segmentation Fault가 발생할 수 있다.
- ASLR에 의해 메모리 주소가 실행마다 달라질 수 있다.
- 포인터 주소를 %p로 출력할 때는 void * 형식이 필요하다.
- 메모리 분석은 허가된 실습 환경에서 수행해야 한다.

---

## 14. 시스템 보안 관련 핵심 개념

### 스택(Stack)

- 함수 호출 및 반환 과정에서 사용되는 메모리 영역
- 지역 변수, 반환 주소 등이 저장될 수 있다.
- LIFO(Last In First Out) 구조
- x86 환경에서는 일반적으로 낮은 주소 방향으로 성장한다.

### 포인터(Pointer)

- 메모리 주소를 저장하는 변수
- 해당 주소를 통해 메모리 데이터에 접근할 수 있다.
- 잘못된 포인터 접근은 프로그램 오류 및
  보안 취약점으로 이어질 수 있다.

### ASLR

Address Space Layout Randomization

- 프로세스의 주요 메모리 영역 배치를 무작위화하는 보호 기법
- 메모리 주소 예측을 어렵게 한다.
- 메모리 기반 공격의 성공 가능성을 낮추는 역할을 한다.

### Segmentation Fault

- 프로그램이 허용되지 않은 메모리 영역에 접근할 때
  발생할 수 있는 오류이다.

### 리버싱(Reverse Engineering)

- 실행 파일 및 프로그램의 내부 동작을 분석하는 과정
- 어셈블리어, 레지스터, 메모리, 실행 흐름 등을 분석한다.
- 악성코드 분석 및 시스템 취약점 분석 등에 활용된다.

---

## 15. 기존 보안 학습과의 연관성

| 학습 분야 | 주요 분석 대상 |
|---|---|
| 네트워크 보안 | 패킷 및 네트워크 트래픽 |
| Snort IDS | 공격 패턴 및 탐지 로그 |
| FortiGate NGFW | 네트워크 공격 탐지 및 차단 |
| FortiWeb WAF | 웹 애플리케이션 공격 |
| AWS 보안 | 클라우드 리소스 및 접근 제어 |
| 시스템 보안 | 프로그램, 프로세스 및 메모리 |
| 리버싱 | 프로그램 내부 명령어 및 실행 흐름 |

기존에는 네트워크 및 인프라 외부에서 발생하는
보안 위협을 분석하였다면, 시스템 보안에서는
프로그램 내부의 실행 구조와 메모리 동작을 분석한다.

---

## 16. 오늘의 핵심 복습

- ADD, SUB, IMUL, IDIV는 산술 연산 명령어이다.
- MOV는 데이터를 복사하는 명령어이다.
- LEA는 유효 주소를 계산하는 명령어이다.
- CMP와 TEST는 연산 결과에 따라 플래그를 변경한다.
- JMP는 무조건 점프 명령어이다.
- JE, JNE, JL, JG, JLE, JGE는 조건부 점프 명령어이다.
- 조건문은 비교와 점프를 통해 구현될 수 있다.
- 반복문은 비교, 연산, 점프를 반복하는 구조이다.
- argc와 argv는 프로그램 실행 인자를 처리한다.
- system()은 셸을 통해 외부 명령어를 실행한다.
- memcmp()는 메모리 영역의 바이트를 비교한다.
- GDB를 활용하여 레지스터와 실행 흐름을 분석할 수 있다.

---

## 17. 학습 소감

C언어의 산술 연산, 조건문, 반복문이 CPU 수준에서
어떻게 처리되는지 학습하였다.

어셈블리어 명령어와 레지스터, 메모리 주소의 관계를
이해하는 데 어려움이 있었으나, 기존에 학습한 C언어의
실행 구조와 연결하여 기본 개념을 정리하였다.

또한 프로그램 실행 인자, 시스템 명령어 실행,
메모리 탐색을 통해 시스템 보안과 리버싱의
기초적인 분석 원리를 학습하였다.

향후 명령어 자체의 암기보다는 프로그램 실행 흐름과
각 명령어의 역할을 이해하는 방향으로 복습할 예정이다.

---

## 18. 향후 복습 계획

- [ ] 주요 레지스터의 역할 복습
- [ ] MOV와 LEA의 차이 이해
- [ ] CMP와 TEST의 차이 이해
- [ ] 조건부 점프 명령어의 동작 원리 복습
- [ ] C언어 조건문과 어셈블리어 실행 흐름 비교
- [ ] For문과 While문의 실행 구조 비교
- [ ] argc와 argv의 역할 복습
- [ ] system()과 OS Command Injection의 관계 이해
- [ ] 포인터 및 메모리 주소 개념 복습
- [ ] GDB를 활용한 레지스터 및 실행 흐름 분석