
# PE 파일 구조 분석 및 메모리 주소 계산

## 1. 학습 개요

- 학습 일자: 2026.12.04
- 학습 주제: PE 파일 구조 분석 및 파일·메모리 주소 계산
- 분석 환경: Windows 7 (32bit)
- 분석 대상: calc(ASLR X).exe
- 분석 도구: PEview, HxD, CFF Explorer

### 학습 목표

- PE 파일의 헤더 및 섹션 구조 이해
- 실행 파일의 디스크 저장 구조와 메모리 로딩 구조 비교
- ImageBase, RVA, VA, RAW의 관계 이해
- Section Alignment와 File Alignment의 차이 이해
- 섹션별 시작 주소 및 크기 계산

---

## 2. PE 파일 구조

PE(Portable Executable)는 Windows 운영체제에서
사용하는 EXE, DLL 등의 실행 파일 형식이다.

PE 파일은 크게 PE Header와 PE Body로 구성된다.

### PE Header

- IMAGE_DOS_HEADER
- MS-DOS Stub Program
- IMAGE_NT_HEADERS
- IMAGE_SECTION_HEADER

### PE Body

- .text
- .data
- .rsrc
- .reloc

PE Header에는 실행 파일을 메모리에 로드하고
실행하는 데 필요한 정보가 저장되어 있으며,
PE Body에는 실제 코드와 데이터 등이 저장되어 있다.

---

## 3. DOS_HEADER

DOS_HEADER는 PE 파일의 가장 앞부분에 위치한다.

- 시작 주소: 0x00000000
- 크기: 0x40 (64 Byte)
- 주요 필드: e_magic, e_lfanew

### e_magic

- 값: 0x5A4D
- 실제 파일의 바이트 배열: 4D 5A
- ASCII 문자: MZ
- DOS 실행 파일의 시그니처

### e_lfanew

NT_HEADERS의 파일 내 시작 위치를 나타낸다.

분석 대상 파일의 e_lfanew 값:

0x000000D8

따라서 NT_HEADERS는 파일의 0xD8 위치에서 시작한다.

---

## 4. MS-DOS Stub Program

DOS 환경에서 해당 실행 파일을 실행할 경우
안내 메시지를 출력하는 프로그램 영역이다.

This program cannot be run in DOS mode.

분석 대상 파일 기준:

- 시작 주소: 0x00000040
- 다음 영역 시작 주소: 0x000000D8
- 크기: 0x98 (152 Byte)

계산:

0xD8 - 0x40 = 0x98

---

## 5. NT_HEADERS

PE 파일의 실행 및 로딩에 필요한 주요 정보를
저장하는 헤더이다.

분석 대상 파일 기준:

- 시작 주소: 0x000000D8
- 크기: 0xF8 (248 Byte)

### NT_HEADERS 구성

| 영역 | 크기 |
|---|---|
| Signature | 4 Byte |
| FILE_HEADER | 20 Byte |
| OPTIONAL_HEADER | 224 Byte |
| 합계 | 248 Byte |

### 5.1 Signature

- 값: 0x00004550
- 실제 바이트 배열: 50 45 00 00
- ASCII: PE
- 크기: 4 Byte

### 5.2 FILE_HEADER

PE 파일의 기본적인 특성을 나타낸다.

| 필드 | 의미 |
|---|---|
| Machine | 대상 CPU 아키텍처 |
| NumberOfSections | 섹션 개수 |
| TimeDateStamp | 파일의 타임스탬프 |
| SizeOfOptionalHeader | Optional Header 크기 |
| Characteristics | 실행 파일의 특성 |

주요 Machine 값:

- 0x014C: x86
- 0x0200: IA-64
- 0x8664: AMD64(x64)

### 5.3 OPTIONAL_HEADER

실행 파일의 메모리 로딩 및 실행에 필요한
주요 정보를 포함한다.

| 필드 | 의미 |
|---|---|
| Magic | PE32 또는 PE32+ 구분 |
| SizeOfCode | 코드 영역의 크기 |
| AddressOfEntryPoint | 실행 시작 지점의 RVA |
| BaseOfCode | 코드 영역의 시작 RVA |
| BaseOfData | 데이터 영역의 시작 RVA(PE32) |
| ImageBase | 기본 메모리 로딩 주소 |
| SectionAlignment | 메모리 섹션 정렬 단위 |
| FileAlignment | 파일 섹션 정렬 단위 |
| SizeOfImage | 메모리 이미지 전체 크기 |
| SizeOfHeaders | 파일 헤더 전체 크기 |
| Subsystem | 프로그램 실행 환경 |
| DllCharacteristics | ASLR, DEP 등 관련 플래그 |
| NumberOfRvaAndSizes | Data Directory 항목 수 |

### 분석 대상 파일의 주요 값

| 항목 | 값 |
|---|---|
| Magic | 0x010B |
| SizeOfCode | 0x52E00 |
| AddressOfEntryPoint | 0x12D6C |
| ImageBase | 0x01000000 |
| SectionAlignment | 0x1000 |
| FileAlignment | 0x200 |
| SizeOfImage | 0xC0000 |
| SizeOfHeaders | 0x400 |

---

## 6. Data Directory

PE 파일에서 사용되는 주요 테이블의 위치와
크기 정보를 저장하는 구조이다.

각 항목은 기본적으로 4 Byte의 주소 필드와
4 Byte의 Size 필드로 구성된다.

| 항목 | 역할 |
|---|---|
| EXPORT Table | 외부에 제공하는 함수 정보 |
| IMPORT Table | 외부 DLL 및 함수 참조 정보 |
| RESOURCE Table | 리소스 정보 |
| BASE RELOCATION Table | 주소 재배치 정보 |
| BOUND IMPORT Table | 사전 바인딩된 DLL 관련 정보 |

---

## 7. Section Header

각 섹션의 이름, 시작 주소, 크기 및 권한 등의
정보를 저장하는 헤더이다.

각 Section Header의 크기는 40 Byte(0x28)이다.

### 주요 필드

| 필드 | 의미 |
|---|---|
| Name | 섹션 이름 |
| VirtualSize | 메모리에서의 실제 섹션 크기 |
| VirtualAddress | 섹션의 시작 RVA |
| SizeOfRawData | 파일에서의 섹션 크기 |
| PointerToRawData | 파일에서의 섹션 시작 위치 |
| Characteristics | 섹션의 속성 및 권한 |

### 7.1 .text 섹션

프로그램의 실행 코드가 저장되는 영역이다.

- 주요 권한: Read, Execute
- Characteristics: 0x60000020

### 7.2 .data 섹션

초기화된 전역 변수, 정적 변수 등의 데이터가
저장되는 영역이다.

- 주요 권한: Read, Write
- Characteristics: 0xC0000040

### 7.3 .rsrc 섹션

프로그램에서 사용하는 리소스가 저장되는 영역이다.

- 아이콘
- 커서
- 문자열
- 기타 리소스

주요 권한: Read

Characteristics: 0x40000040

### 7.4 .reloc 섹션

실행 파일이 기본 ImageBase와 다른 주소에
로드될 경우 필요한 주소 재배치 정보가 저장된다.

- 주요 속성: Read, Discardable
- Characteristics: 0x42000040

---

## 8. 섹션별 분석 데이터

분석 대상: calc(ASLR X).exe

| Section | RVA | Virtual Size | RAW | Raw Size |
|---|---|---|---|---|
| .text | 0x1000 | 0x52CA1 | 0x400 | 0x52E00 |
| .data | 0x54000 | 0x40C0 | 0x53200 | 0x4200 |
| .rsrc | 0x59000 | 0x62798 | 0x57400 | 0x62800 |
| .reloc | 0xBC000 | 0x3B3C | 0xB9C00 | 0x3C00 |

Virtual Size와 Raw Size는 동일하지 않을 수 있다.

파일과 메모리의 정렬 단위가 다르기 때문에
섹션 사이에 Padding 영역이 발생할 수 있다.

---

## 9. ImageBase, RVA, VA, RAW

### ImageBase

PE 파일이 메모리에 로드될 때 사용하는
기본 시작 주소이다.

### RVA (Relative Virtual Address)

이미지가 로드된 시작 주소를 기준으로 하는
상대적인 메모리 주소이다.

### VA (Virtual Address)

프로세스의 가상 메모리상 주소이다.

### RAW (File Offset)

디스크에 저장된 실행 파일의 시작 위치를
기준으로 하는 파일 내 상대 위치이다.

### 주소 변환 공식

VA = ImageBase + RVA

RVA = VA - ImageBase

RAW = RVA - Section RVA + PointerToRawData

RVA = RAW - PointerToRawData + Section RVA

※ VA 계산에서 ImageBase는 실제 로드된 주소를 사용한다.

※ RAW와 RVA 변환 공식은 해당 섹션의 실제 파일
   데이터에 대응하는 범위에서 적용해야 한다.

---

## 10. 섹션별 VA 계산

분석 대상 파일은 ASLR이 비활성화되어 있으며,
교재에서는 기본 ImageBase에 로드된 상황을 가정한다.

ImageBase = 0x01000000

### .text

VA = 0x01000000 + 0x00001000
   = 0x01001000

### .data

VA = 0x01000000 + 0x00054000
   = 0x01054000

### .rsrc

VA = 0x01000000 + 0x00059000
   = 0x01059000

### .reloc

VA = 0x01000000 + 0x000BC000
   = 0x010BC000

---

## 11. Entry Point 주소 계산

AddressOfEntryPoint는 프로그램의 실행 시작
지점을 나타내는 RVA이다.

분석 대상 파일 기준:

- ImageBase: 0x01000000
- Entry Point RVA: 0x00012D6C

### RVA to VA

VA = 0x01000000 + 0x00012D6C
   = 0x01012D6C

### RVA to RAW

Entry Point는 .text 섹션에 위치한다.

- Section RVA: 0x1000
- PointerToRawData: 0x400

RAW = 0x12D6C - 0x1000 + 0x400
    = 0x1216C

따라서 해당 Entry Point는 파일의 0x1216C
위치에 대응한다.

---

## 12. File Alignment와 Section Alignment

### File Alignment

디스크에 저장된 PE 파일의 섹션 데이터를
정렬하기 위한 단위이다.

분석 대상 파일:

0x200 = 512 Byte

### Section Alignment

PE 파일이 메모리에 로드될 때 섹션의 시작
위치를 정렬하기 위한 단위이다.

분석 대상 파일:

0x1000 = 4096 Byte

### 정렬 예시

| 실제 데이터 크기 | 파일 정렬 크기 | 메모리 정렬 크기 |
|---|---|---|
| 512 Byte | 512 Byte | 4096 Byte |
| 6000 Byte | 6144 Byte | 8192 Byte |

파일과 메모리의 정렬 단위가 다르므로
RAW와 RVA가 서로 다른 값을 가질 수 있다.

---

## 13. PE Header 영역별 주소 계산

| 영역 | File Offset | VA | 크기 |
|---|---|---|---|
| DOS_HEADER | 0x00000000 | 0x01000000 | 0x40 |
| MS-DOS Stub | 0x00000040 | 0x01000040 | 0x98 |
| NT_HEADERS | 0x000000D8 | 0x010000D8 | 0xF8 |
| Section Header .text | 0x000001D0 | 0x010001D0 | 0x28 |
| Section Header .data | 0x000001F8 | 0x010001F8 | 0x28 |
| Section Header .rsrc | 0x00000220 | 0x01000220 | 0x28 |
| Section Header .reloc | 0x00000248 | 0x01000248 | 0x28 |

마지막 Section Header의 다음 주소:

0x248 + 0x28 = 0x270

교재의 PPT에서는 0x270 이후부터 첫 번째
섹션 이전까지 BOUND IMPORT 및 여유 영역을
포함하는 구조로 표현하고 있다.

### 첫 번째 섹션 시작 위치

- 파일: 0x00000400
- 메모리: 0x01001000

---

## 14. PE Body 영역별 주소 계산

### 파일 구조

| Section | 시작 주소 | 다음 영역 시작 주소 | 크기 |
|---|---|---|---|
| .text | 0x400 | 0x53200 | 0x52E00 |
| .data | 0x53200 | 0x57400 | 0x4200 |
| .rsrc | 0x57400 | 0xB9C00 | 0x62800 |
| .reloc | 0xB9C00 | 0xBD800 | 0x3C00 |

파일 전체 크기: 0xBD800 (776192 Byte)

파일의 마지막 주소: 0x000BD7FF

### 메모리 구조

| Section | 시작 VA | 다음 경계 주소 | 정렬 크기 |
|---|---|---|---|
| .text | 0x01001000 | 0x01054000 | 0x53000 |
| .data | 0x01054000 | 0x01059000 | 0x5000 |
| .rsrc | 0x01059000 | 0x010BC000 | 0x63000 |
| .reloc | 0x010BC000 | 0x010C0000 | 0x4000 |

메모리 이미지 전체 크기:

0xC0000 = 786432 Byte

메모리 이미지의 마지막 주소:

0x01000000 + 0xC0000 - 1
= 0x010BFFFF

---

## 15. Padding 영역 계산

Padding은 정렬 단위를 충족하기 위해 발생하는
여유 공간이다.

교재의 구조도를 기준으로 다음과 같이 계산한다.

### 파일 Padding 계산

Raw Size - Virtual Size

| Section | 계산 | Padding |
|---|---|---|
| .text | 0x52E00 - 0x52CA1 | 0x15F |
| .data | 0x4200 - 0x40C0 | 0x140 |
| .rsrc | 0x62800 - 0x62798 | 0x68 |
| .reloc | 0x3C00 - 0x3B3C | 0xC4 |

### 메모리 정렬 여유 공간 계산

메모리 정렬 크기 - Virtual Size

| Section | 계산 | 여유 공간 |
|---|---|---|
| .text | 0x53000 - 0x52CA1 | 0x35F |
| .data | 0x5000 - 0x40C0 | 0xF40 |
| .rsrc | 0x63000 - 0x62798 | 0x868 |
| .reloc | 0x4000 - 0x3B3C | 0x4C4 |

※ 위 계산은 분석 대상 파일의 구조를 기준으로 한다.
   모든 PE 파일에서 Raw Size가 Virtual Size보다
   크거나 모든 여유 공간이 NULL인 것은 아니다.

---

## 16. ASLR (Address Space Layout Randomization)

프로그램 및 라이브러리 등의 메모리 배치 주소를
무작위화하여 주소 예측을 어렵게 하는 보안 기술이다.

### 주요 목적

- 고정된 메모리 주소에 의존하는 공격 완화
- 메모리 취약점 악용 난이도 증가
- 실행 환경의 주소 예측 가능성 감소

PE 파일에서는 Optional Header의
DllCharacteristics 필드를 통해 관련 설정을
확인할 수 있다.

IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE

- Flag: 0x0040

ASLR이 적용되면 실제 로딩 주소가 PE Header에
기록된 기본 ImageBase와 달라질 수 있다.

---

## 17. 분석 도구별 역할

### PEview

- PE Header 구조 확인
- Optional Header 필드 확인
- Section Header 분석
- RVA, Raw Size, Virtual Size 확인

### HxD

- 실행 파일의 원시 바이트 확인
- 16진수 데이터 분석
- File Offset 확인
- MZ 및 PE 시그니처 확인
- 리틀 엔디언 바이트 배열 확인

### CFF Explorer

- PE 파일 구조 확인 및 분석
- PE Header 및 Section 정보 확인
- Import, Export 등 주요 정보 확인

---

## 18. 보안 관점에서의 PE 분석

PE 파일 구조 분석은 실행 파일의 특성을 파악하고
악성코드 분석 및 리버싱을 수행하기 위한 기초이다.

### 주요 활용 분야

- 악성코드 정적 분석
- 실행 파일의 비정상적인 섹션 확인
- Import Table 기반 API 사용 정보 분석
- 섹션별 읽기, 쓰기, 실행 권한 확인
- 패킹 여부에 대한 분석 단서 확보
- ASLR 및 DEP 관련 설정 확인

특정 섹션이나 권한이 비정상적으로 보이더라도
해당 정보만으로 악성코드 여부를 확정할 수는 없다.

추가적인 정적 및 동적 분석이 필요하다.

---

## 19. 핵심 개념 정리

- PE Header는 실행 파일의 구조 및 로딩 정보를 저장한다.
- PE Body는 실제 코드와 데이터 등을 저장한다.
- RVA는 이미지 시작 주소 기준 상대 주소이다.
- VA는 가상 메모리상 주소이다.
- RAW는 파일 내 상대 위치이다.
- Virtual Size와 Raw Size는 서로 다를 수 있다.
- File Alignment와 Section Alignment는 정렬 기준이다.
- ASLR은 메모리 배치 주소의 예측을 어렵게 한다.
- .reloc은 주소 재배치에 필요한 정보를 저장한다.

---

## 20. 학습 소감 및 복습 방향

PE 파일의 헤더 및 섹션 구조를 중심으로
파일과 메모리에서의 주소 차이를 학습하였다.

ImageBase, RVA, VA, RAW의 관계와
File Alignment 및 Section Alignment의 차이를
중점적으로 복습할 필요가 있다.

각 주소를 단순히 암기하기보다는
헤더의 정보를 바탕으로 주소를 계산하는 원리와
실행 파일이 메모리에 로드되는 과정을 이해하는
것을 목표로 한다.

향후 악성코드 분석 및 시스템 보안 학습에서
PE 파일 구조 분석의 기초 개념을 활용할 수
있도록 지속적으로 복습할 예정이다.
