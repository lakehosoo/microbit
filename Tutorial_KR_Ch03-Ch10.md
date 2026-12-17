# micro:bit 튜토리얼 한글판 (Chapter 3 ~ Chapter 10)

> 원문: `Tutorial.pdf` (Freenove Ultimate Starter Kit for micro:bit, p.48 ~ p.127 / 인쇄 페이지 42 ~ 121)

---

## 목차

- [Chapter 3 LED](#chapter-3-led)
  - [Project 3.1 깜빡이기 (Blink)](#project-31-깜빡이기-blink)
- [Chapter 4 버튼과 LED (Button and LED)](#chapter-4-버튼과-led-button-and-led)
  - [Project 4.1 버튼으로 LED 제어하기 (Control LED by Button)](#project-41-버튼으로-led-제어하기-control-led-by-button)
  - [Project 4.2 탁상 스탠드 (Table Lamp)](#project-42-탁상-스탠드-table-lamp)
- [Chapter 5 LED 바 그래프 (LED Bar Graph)](#chapter-5-led-바-그래프-led-bar-graph)
  - [Project 5.1 흐르는 불빛 (Flowing Light)](#project-51-흐르는-불빛-flowing-light)
- [Chapter 6 PWM](#chapter-6-pwm)
  - [Project 6.1 숨쉬는 불빛 (Breathing Light)](#project-61-숨쉬는-불빛-breathing-light)
- [Chapter 7 RGB LED](#chapter-7-rgb-led)
  - [Project 7.1 단색 조명 (Monochromatic Light)](#project-71-단색-조명-monochromatic-light)
  - [Project 7.2 다채로운 조명 (Multicolored Light)](#project-72-다채로운-조명-multicolored-light)
- [Chapter 8 네오픽셀 (Neopixel)](#chapter-8-네오픽셀-neopixel)
  - [Project 8.1 무지개 물결 조명 (Rainbow Water Light)](#project-81-무지개-물결-조명-rainbow-water-light)
- [Chapter 9 부저 (Buzzer)](#chapter-9-부저-buzzer)
  - [부저 및 트랜지스터 부품 지식 (Component Knowledge)](#부저-및-트랜지스터-부품-지식-component-knowledge)
  - [Project 9.1 능동 부저 (Active Buzzer)](#project-91-능동-부저-active-buzzer)
  - [Project 9.2 생일 축하 멜로디 (Happy Birthday Melody)](#project-92-생일-축하-멜로디-happy-birthday-melody)
  - [Project 9.3 사용자 정의 멜로디 (Custom Melody)](#project-93-사용자-정의-멜로디-custom-melody)
- [Chapter 10 시리얼 통신 (Serial Communication)](#chapter-10-시리얼-통신-serial-communication)
  - [Project 10.1 데이터 표시하기 (Display the Data)](#project-101-데이터-표시하기-display-the-data)

---

## Chapter 3 LED

이 장에서는 외부 LED를 제어하는 방법을 배웁니다.

### Project 3.1 깜빡이기 (Blink)

이 프로젝트에서는 micro:bit를 사용하여 외부 LED가 깜빡이도록 제어합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Expansion board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M (Jumper F/M) | x2 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 저항 220Ω (Resistor 220Ω) | x1 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |
| LED | x1 | ![LED](Tutorial_KR_images/shared_05_xref747.png) |

#### 회로 지식 (Circuit Knowledge)

##### 전류 (Current)

전류($I$)의 단위는 암페어(A)입니다. $1\text{A} = 1000\text{mA}$, $1\text{mA} = 1000\mu\text{A}$입니다.

전류가 흐르려면 전자 부품들로 구성된 **폐회로(Closed loop)**가 반드시 필요합니다. 아래 그림에서 왼쪽은 닫힌 루프 회로이므로 전류가 흐르지만, 오른쪽은 회로가 끊어져 있어(개방 회로) 전류가 흐르지 않습니다.

![폐회로와 개방 회로](Tutorial_KR_images/ch03_p049_fig01.png)

##### 저항 (Resistor)

저항($R$)의 측정 단위는 옴($\Omega$)입니다. $1\text{M}\Omega = 1000\text{k}\Omega$, $1\text{k}\Omega = 1000\Omega$입니다.

저항은 전자 회로에서 전류의 흐름을 제한하거나 조절하는 수동 전자 부품입니다. 아래 그림의 왼쪽은 실제 저항의 모습이며, 오른쪽은 회로도(Schematic)에서 저항을 표시할 때 사용하는 기호입니다.

![저항 실물과 회로 기호](Tutorial_KR_images/ch03_p049_fig02.png)

저항 몸체에 표시된 색띠(Color bands)는 저항값을 나타내는 약식 코드입니다. 저항 색띠 읽는 법에 대한 자세한 내용은 키트 패키지에 동봉된 카드를 참고하세요.

전압이 일정할 때 회로에 더 큰 저항을 연결할수록 흐르는 전류는 줄어듭니다. 전류, 전압, 저항 사이의 관계는 **옴의 법칙(Ohm's Law)**으로 표현됩니다:

$$I = \frac{V}{R}$$

여기서 $I$는 전류(Current), $V$는 전압(Voltage), $R$은 저항(Resistance)입니다. 세 값 중 두 가지를 알면 나머지 한 값을 구할 수 있습니다.

아래 회로에서 저항 R1에 흐르는 전류는 다음과 같습니다:

$$I = \frac{U}{R} = \frac{5\text{V}}{10\text{k}\Omega} = 0.0005\text{A} = 0.5\text{mA}$$

![옴의 법칙 예시 회로](Tutorial_KR_images/ch03_p050_fig01.png)

> **경고 (WARNING):** 전원의 양극과 음극을 저항값이 매우 낮은 물체(예: 금속 물체나 피복이 벗겨진 전선)로 직접 연결하지 마세요. 이는 **단락(쇼트, Short)**을 일으켜 과도한 전류가 흐르게 하며, 전원 장치와 전자 부품을 손상시킬 수 있습니다.

> **참고 (Note):** LED나 일반 다이오드와 달리 저항은 극성이 없는 **무극성(non-polar)** 부품입니다. 회로에 어느 방향으로 꽂아도 동일하게 동작합니다.

##### 아날로그 신호와 디지털 신호 (Analog signal and Digital signal)

**아날로그 신호(Analog Signal)**는 시간과 값 모두 연속적인 신호입니다. 반면, **디지털 신호(Digital Signal)** 또는 이산 시간 신호(discrete-time signal)는 일련의 불연속적인 값들로 이루어진 시계열 신호입니다. 일상생활 속 대부분의 신호는 아날로그 신호입니다. 예를 들어 하루 동안의 기온은 연속적으로 변하며, 0℃에서 10℃로 순간적으로 뛰어오르지 않습니다. 그러나 디지털 신호는 값이 순간적으로 바뀔 수 있으며, 이러한 변화는 이진 코드의 기본인 숫자 **1**과 **0**으로 표현됩니다.

두 신호의 차이는 아래 그래프로 비교하면 쉽게 이해할 수 있습니다.

![아날로그 신호와 디지털 신호 비교](Tutorial_KR_images/ch03_p050_fig02.png)

아날로그 신호는 곡선 파형이고, 디지털 신호는 **구형파(사각파, Square Waves)** 형태임을 알 수 있습니다. 실제 응용에서는 0과 1의 연속으로 구성된 이진 신호를 디지털 신호로 자주 사용합니다. 이진 신호는 오직 두 가지 값(0 또는 1)만 가지므로 안정성과 신뢰성이 매우 높습니다. 또한 아날로그 신호와 디지털 신호는 서로 변환할 수 있습니다.

##### 로우 레벨과 하이 레벨 (Low level and high level)

회로에서 이진값(0과 1)은 **로우 레벨(Low level)**과 **하이 레벨(High level)**로 표현됩니다.

로우 레벨은 일반적으로 접지 전압(0V)과 같고, 하이 레벨은 일반적으로 부품의 동작 전압과 같습니다. micro:bit의 로우 레벨은 **0V**, 하이 레벨은 **3.3V**입니다(아래 그림 참조). micro:bit의 I/O 포트가 하이 레벨을 출력하면 LED와 같은 저전력 부품을 직접 구동할 수 있습니다.

![micro:bit의 로우 레벨(0V)과 하이 레벨(3.3V)](Tutorial_KR_images/ch03_p051_fig01.png)

#### 부품 지식 (Component Knowledge)

부품을 더 잘 활용하기 위해 기본 특성을 알아봅시다.

##### 점퍼선 (Jumper)

점퍼선은 양 끝 단자를 꽂아 부품들을 서로 연결하기 위한 전선입니다. 점퍼선 단자에는 수 커넥터(Male, 핀 형태)와 암 커넥터(Female, 소켓/슬롯 형태)가 있어 다음 3가지 유형으로 나뉩니다.

| 종류 | 이미지 |
| :--- | :--- |
| 점퍼선 M/M (수/수) | ![Jumper M/M](Tutorial_KR_images/shared_08_xref769.png) |
| 점퍼선 F/F (암/암) | ![Jumper F/F](Tutorial_KR_images/ch03_p051_fig03.png) |
| 점퍼선 F/M (암/수) | ![Jumper F/M](Tutorial_KR_images/shared_07_xref743.png) |

##### 브레드보드 (Breadboard)

브레드보드에는 점퍼선이나 부품을 꽂을 수 있는 작은 구멍들이 많이 있습니다. 이 구멍들 중 일부는 브레드보드 내부에서 서로 전기적으로 연결되어 있습니다. 아래 그림은 브레드보드의 구멍(소켓) 열들이 내부적으로 어떻게 연결되어 있는지를 보여줍니다. 상하단 전원 레일은 가로 방향(파란색/빨간색 선)으로 연결되어 있고, 중앙 영역의 각 열은 세로 방향 5칸씩(초록색 선) 전기적으로 연결되어 있습니다.

![브레드보드 내부 연결 구조](Tutorial_KR_images/ch03_p052_fig01.png)

##### LED

LED는 다이오드의 한 종류입니다. 모든 다이오드는 두 개의 극을 가지며 전류가 올바른 방향으로 흐를 때만 작동합니다. LED는 **긴 다리(+)**를 전원의 양극 출력에 연결하고, **짧은 다리(-)**를 음극 출력 즉 접지(GND)에 연결해야만 켜집니다. 이러한 부품을 **극성(Polar)** 부품이라고 합니다(일방통행 도로를 떠올리면 됩니다).

일반적인 2핀 다이오드는 모두 이와 동일한 특성을 가집니다. 다이오드는 양극(+) 전압이 음극(-) 전압보다 높을 때만 동작하며, 일반 LED의 동작 전압 범위는 약 1.9V ~ 3.4V로 좁습니다. 3.3V보다 훨씬 높은 전압을 인가하면 LED가 손상되어 타버릴 수 있습니다.

![LED 실물 극성과 회로 기호](Tutorial_KR_images/ch03_p052_fig03.png)

> **참고 (Note):** LED를 전원에 직접 연결하면 과전류로 인해 부품이 손상될 수 있습니다. 사용할 LED에는 반드시 적절한 저항값의 저항을 직렬로 연결해야 합니다.

#### 회로 연결 (Circuit)

배선할 때는 회로의 모든 전원을 분리한 상태에서 아래 회로도에 따라 회로를 구성하는 것이 좋습니다. (**micro:bit 보드를 확장 보드에 반대로 꽂지 않도록 주의하세요.**)

LED의 양극(긴 다리)은 저항에 연결하고, 음극(짧은 다리)은 GND에 연결합니다. 회로 구성이 끝나고 연결이 올바른지 확인한 후, USB 케이블로 PC와 micro:bit를 연결하여 전원을 공급합니다.

> **주의 (CAUTION):** 어떠한 형태의 단락(쇼트)도 발생하지 않도록 주의하세요(특히 5V와 GND, 또는 3.3V와 GND가 직접 연결되지 않도록 주의하세요)!
>
> **경고 (WARNING):** 단락이 발생하면 회로에 과도한 전류가 흘러 부품이 심하게 발열하고 micro:bit가 영구적으로 손상될 수 있습니다!

##### 회로도 (Schematic diagram)

![Project 3.1 회로도](Tutorial_KR_images/ch03_p053_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 3.1 하드웨어 연결도](Tutorial_KR_images/ch03_p053_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/03.1_Blink` | `Blink.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 3.1 MakeCode 전체 화면](Tutorial_KR_images/ch03_p054_fig01.png)

코드를 micro:bit에 다운로드하면 브레드보드의 LED가 깜빡이기 시작합니다.

코드에서는 `P0` 포트에 `1`을 출력하여 LED를 켜고, 500ms 동안 대기한 뒤 `P0` 포트에 `0`을 출력하여 LED를 끕니다. 다시 500ms 동안 대기한 후 LED를 다시 켭니다. 이 과정을 계속 반복함으로써 LED가 깜빡이게 됩니다.

![Project 3.1 블록 코드 상세](Tutorial_KR_images/ch03_p054_fig02.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![pause 블록](Tutorial_KR_images/ch03_p055_fig01.png) | 설정한 밀리초(ms) 동안 프로그램을 일시 정지합니다. 프로그램 실행 속도를 늦출 때 사용할 수 있습니다. |
| ![digital write pin 블록](Tutorial_KR_images/ch03_p055_fig02.png) | micro:bit 보드의 지정한 핀에 디지털 신호(`0` 또는 `1`)를 출력합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/03.1_Blink` | `Blink.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 3.1 Mu 에디터 화면](Tutorial_KR_images/ch03_p055_fig03.png)

코드를 micro:bit에 다운로드(Flash)하면 브레드보드의 LED가 깜빡이기 시작합니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    pin0.write_digital(1)
    sleep(500)
    pin0.write_digital(0)
    sleep(500)
```

> **참고:** 원본 PDF 본문 코드 박스에는 `sleep(100)`으로 인쇄되어 있으나, 실제 프로젝트 파일(`Blink.py`), Mu 스크린샷 및 설명과 일치하도록 `sleep(500)`을 기준으로 표기했습니다.

코드에서는 `P0` 포트에 `1`을 출력해 LED를 켜고, 500ms 대기 후 `P0` 포트에 `0`을 출력해 LED를 끕니다. 다시 500ms 대기 후 LED를 켜는 과정을 반복하여 LED가 깜빡이게 됩니다.

핀 P0에 하이 레벨 출력:

```python
pin0.write_digital(1)
```

500ms 지연(대기):

```python
sleep(500)
```

이후 로우 레벨을 출력하고 다시 500ms 대기하며 위 동작을 반복합니다.

##### 함수 참고 (Reference)

- **`pin.write_digital(value)`**
  - `value`가 `1`이면 핀을 하이 레벨(High)로, `0`이면 로우 레벨(Low)로 설정합니다.
  - 자세한 내용: https://microbit-micropython.readthedocs.io/en/latest/pin.html

---

## Chapter 4 버튼과 LED (Button and LED)

일반적으로 완전한 자동 제어 장치는 **입력(INPUT)**, **제어(CONTROL)**, **출력(OUTPUT)**의 세 가지 핵심 요소로 구성됩니다. 이전 장에서는 LED가 출력 장치였고 micro:bit가 제어 장치였습니다. 실제 응용에서는 단순히 LED를 깜빡이는 것뿐만 아니라, 장치가 주변 환경을 감지하거나 명령을 입력받아 LED를 켜거나 부저를 울리는 등 적절한 동작을 수행하도록 만듭니다.

![자동 제어 시스템 구성도: 입력 → 제어 → 출력](Tutorial_KR_images/ch04_p057_diagram_io.png)

이번 장에서는 푸시 버튼 스위치를 이용해 LED를 제어하는 간단한 제어 시스템을 만들어 보겠습니다.

### Project 4.1 버튼으로 LED 제어하기 (Control LED by Button)

이 프로젝트에서는 푸시 버튼 스위치로 LED의 상태를 제어합니다. 버튼을 누르고 있는 동안에는 LED가 켜지고, 버튼에서 손을 떼면 LED가 꺼집니다. 이러한 동작 방식을 **모멘터리 스위치(Momentary Switch, 순간 작동 스위치)**라고 합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Expansion board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M | x4 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 M/M | x1 | ![점퍼선 M/M](Tutorial_KR_images/ch04_p058_fig06.png) |
| 저항 220Ω | x1 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |
| 저항 1kΩ | x2 | ![저항 1kΩ](Tutorial_KR_images/shared_09_xref817.png) |
| LED | x1 | ![LED](Tutorial_KR_images/shared_05_xref747.png) |
| 푸시 버튼 스위치 (Push Button Switch) | x1 | ![푸시 버튼 스위치](Tutorial_KR_images/ch04_p058_fig09.png) |

#### 회로 지식 (Circuit Knowledge)

##### 푸시 버튼 스위치 연결 방법 (Connection of Push Button Switch)

푸시 버튼 스위치를 회로에 직접 연결해 LED를 켜고 끌 수도 있지만, 디지털 회로에서는 푸시 버튼 스위치를 **입력 신호**로 사용해야 합니다. 권장하는 연결 방식은 다음과 같습니다.

![풀업(Pull-up) 푸시 버튼 스위치 회로](Tutorial_KR_images/ch04_p059_fig01.png)

위 회로도에서는 버튼이 눌리지 않았을 때 I/O 포트에서 **3.3V(하이 레벨)**가 감지되고, 버튼을 누르면 **0V(로우 레벨)**가 감지됩니다. 여기서 저항 **R2**는 I/O 포트가 실수로 하이 레벨 출력 모드로 설정되었을 때를 대비한 보호 저항입니다. R2가 없으면 버튼이 눌렸을 때 포트가 접지(음극)에 직접 연결되어 단락(쇼트)이 발생할 수 있습니다.

아래 회로도는 또 다른 연결 방식(풀다운 방식)으로, 버튼을 눌렀을 때와 떼었을 때 I/O 포트에서 감지되는 레벨이 위 회로와 반대가 됩니다(눌리지 않았을 때 0V, 눌렀을 때 3.3V).

![풀다운(Pull-down) 푸시 버튼 스위치 회로](Tutorial_KR_images/ch04_p059_fig02.png)

#### 회로 연결 (Circuit)

`P0` 핀으로 버튼 입력을 감지하고, `P1` 핀으로 LED를 제어합니다.

##### 회로도 (Schematic diagram)

![Project 4.1 회로도](Tutorial_KR_images/ch04_p060_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 4.1 하드웨어 연결도](Tutorial_KR_images/ch04_p060_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/04.1_ButtonAndLED` | `ButtonAndLED.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 4.1 MakeCode 전체 화면](Tutorial_KR_images/ch04_p061_fig01.png)

코드를 micro:bit에 다운로드합니다. 버튼을 누르면 LED가 켜지고, 버튼에서 손을 떼면 LED가 꺼집니다.

프로그램에서는 `P0` 핀의 전압 레벨을 읽어 버튼이 눌렸는지 판단합니다.

![P0 핀 디지털 읽기 조건 블록](Tutorial_KR_images/ch04_p061_fig02.png)

`P0` 핀이 로우 레벨(`0`)이면 버튼이 눌렸다는 뜻이므로, `P1` 핀에 `1`을 출력하여 LED를 켭니다.

![P1 핀에 1 출력 블록](Tutorial_KR_images/ch04_p061_fig03.png)

그렇지 않으면 `P1` 핀에 `0`을 출력하여 LED를 끕니다.

![P1 핀에 0 출력 블록](Tutorial_KR_images/ch04_p061_fig04.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![digital read pin 블록](Tutorial_KR_images/ch04_p061_fig05.png) | micro:bit 보드의 지정한 핀에서 디지털 신호(`0` 또는 `1`)를 읽어옵니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/04.1_ButtonAndLED` | `ButtonAndLED.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 4.1 Mu 에디터 화면](Tutorial_KR_images/ch04_p062_fig01.png)

코드를 micro:bit에 다운로드합니다. 버튼을 누르면 LED가 켜지고, 버튼에서 손을 떼면 LED가 꺼집니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    buttonState = pin0.read_digital()
    if buttonState == 0:
        pin1.write_digital(1)
    else:
        pin1.write_digital(0)
```

프로그램에서는 `P0` 핀의 레벨을 읽어 `buttonState` 변수에 저장한 뒤 버튼이 눌렸는지 확인합니다.

```python
buttonState = pin0.read_digital()
```

읽어온 `P0` 핀의 값이 로우 레벨(`0`)이면 버튼이 눌린 상태이므로 `P1` 핀에 `1`을 출력하여 LED를 켭니다. 그렇지 않으면 `P1` 핀에 `0`을 출력하여 LED를 끕니다.

```python
if buttonState == 0:
    pin1.write_digital(1)
else:
    pin1.write_digital(0)
```

##### 함수 참고 (Reference)

- **`pin.read_digital()`**
  - 핀이 하이 레벨이면 `1`, 로우 레벨이면 `0`을 반환합니다.
  - 자세한 내용: https://microbit-micropython.readthedocs.io/en/latest/pin.html

---

### Project 4.2 탁상 스탠드 (Table Lamp)

이 프로젝트에서는 탁상 스탠드처럼 동작하는 LED를 만듭니다. 사용하는 부품과 회로는 이전 프로젝트(Project 4.1)와 완전히 동일하지만 동작 방식이 다릅니다. 버튼을 한 번 누르면 LED가 켜지고, 다시 한 번 누르면 LED가 꺼집니다. 즉, 초인종처럼 누르고 있을 때만 켜지는 순간 작동(Momentary) 방식이 아니라, 버튼에서 손을 떼어도 켜진 상태가 유지되는 토글(Toggle) 방식입니다.

#### 부품 목록 (Component List)

이전 프로젝트(Project 4.1)와 동일합니다.

#### 회로 지식 (Circuit Knowledge)

##### 푸시 버튼 디바운스 (Debounce for Push Button)

푸시 버튼 스위치를 누르면 신호 상태가 한 상태에서 다른 상태로 즉시 깔끔하게 전환되지 않습니다. 미세한 기계적 진동(접점 떨림) 때문에 새로운 상태로 안정되기 전 짧은 시간 동안 신호가 반복적으로 흔들리는 현상이 발생합니다. 이 시간은 사람이 감지하기에는 너무 짧지만, 고속으로 동작하는 마이크로컨트롤러는 이를 감지합니다. 버튼에서 손을 뗄 때도 마찬가지입니다. 이러한 원치 않는 현상을 **바운스(Bounce, 채터링)**라고 합니다.

![이상적인 상태(Ideal state)와 실제 바운스 상태(Virtual state) 파형 비교](Tutorial_KR_images/ch04_p064_fig01.png)

따라서 푸시 버튼 스위치의 상태를 단순하게 바로 감지하면, 버튼을 한 번 눌렀는데도 여러 번 눌렸다가 떼어진 것처럼 인식될 수 있습니다. 이러한 진동(채터링)은 고속으로 동작하는 마이크로컨트롤러가 잘못된 판단을 내리게 만듭니다. 따라서 바운스의 영향을 제거(디바운싱, Debouncing)해야 합니다.

해결 방법은 버튼의 상태를 여러 번 확인하는 것입니다. 일정 시간이 지난 후에도 버튼 상태가 안정적으로 유지될 때만 실제로 버튼이 눌린(ON) 상태로 판단합니다.

#### 회로 연결 (Circuit)

이전 프로젝트(Project 4.1)와 동일합니다.

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/04.2_TableLamp` | `TableLamp.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 4.2 MakeCode 전체 화면](Tutorial_KR_images/ch04_p065_fig01.png)

코드를 micro:bit에 다운로드한 뒤 버튼을 한 번 누르면 LED가 켜지고, 한 번 더 누르면 LED가 꺼집니다.

프로그램에서는 버튼이 눌린 것을 처음 감지하면, 버튼이 눌릴 때 발생하는 바운스를 건너뛰기 위해 10ms 대기한 뒤 버튼이 여전히 눌려 있는지 다시 확인합니다. 두 번째 확인에서도 눌린 상태가 감지되면 버튼이 안정적으로 눌린 것으로 간주합니다. 그렇지 않으면 바운스로 판단하여 감지를 중단합니다.

![버튼 눌림 디바운스 블록](Tutorial_KR_images/ch04_p066_fig01.png)

버튼이 눌린 것으로 확정되면 `status` 변수의 값을 반전시킵니다. `status`는 현재 LED의 켜짐/꺼짐 상태를 저장하는 변수입니다. 그런 다음 새 `status` 값을 `P1` 포트에 출력하여 LED를 제어합니다.

![LED 상태 반전 및 출력 블록](Tutorial_KR_images/ch04_p066_fig02.png)

위 동작이 끝나면 프로그램은 버튼에서 손을 떼었는지 확인합니다. 마찬가지로 버튼이 떼어질 때의 바운스를 제거하기 위해 버튼이 눌려 있는 동안 10ms씩 대기합니다.

![버튼 해제 대기 및 디바운스 블록](Tutorial_KR_images/ch04_p066_fig03.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![변수 할당 블록](Tutorial_KR_images/ch04_p066_fig04.png) | 등호(`=`)를 사용하여 변수에 원하는 숫자나 문자열 값을 저장합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/04.2_TableLamp` | `TableLamp.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 4.2 Mu 에디터 화면](Tutorial_KR_images/ch04_p067_fig01.png)

코드를 micro:bit에 다운로드한 뒤 버튼을 한 번 누르면 LED가 켜지고, 다시 누르면 LED가 꺼집니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

status = 0

while True:
    if pin0.read_digital() == 0:
        sleep(10)
        if pin0.read_digital() == 0:
            if status == 0:
                status = 1
            else:
                status = 0
            pin1.write_digital(status)
            while pin0.read_digital() == 0:
                sleep(10)
```

프로그램에서는 버튼이 눌린 것을 처음 감지하면 바운스의 영향을 제거하기 위해 10ms 동안 대기한 뒤 버튼이 여전히 눌려 있는지 다시 확인합니다. 두 번째 확인에서도 눌려 있으면 버튼이 안정적으로 눌린 것으로 판단하며, 그렇지 않으면 바운스로 간주하고 이 조건문을 빠져나옵니다.

```python
if pin0.read_digital() == 0:
    sleep(10)
    if pin0.read_digital() == 0:
```

버튼이 눌린 것으로 확인되면 LED 상태를 저장하는 변수 `status`의 값을 바꾼 뒤, 변경된 `status` 값을 `P1` 포트에 출력하여 LED를 제어합니다.

```python
if status == 0:
    status = 1
else:
    status = 0
pin1.write_digital(status)
```

위 작업이 끝난 후에는 버튼에서 손을 떼었는지 감지하며, 손을 뗄 때 발생하는 바운스도 동일하게 대기 시간으로 제거합니다.

```python
while pin0.read_digital() == 0:
    sleep(10)
```

---

## Chapter 5 LED 바 그래프 (LED Bar Graph)

앞서 단일 LED를 깜빡이는 방법을 배웠습니다. 이번 장에서는 새로운 부품인 **LED 바 그래프(LED Bar Graph)**를 배워봅니다.

### Project 5.1 흐르는 불빛 (Flowing Light)

이 프로젝트에서는 LED 바 그래프를 사용하여 물이 흐르는 듯한 불빛(Flowing Water Light) 효과를 만듭니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Expansion board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| 저항 220Ω (Resistor 220Ω) | x10 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |
| 점퍼선 F/M (Jumper F/M) | x11 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| LED 바 그래프 (LED bar graph) | x1 | ![LED 바 그래프](Tutorial_KR_images/ch05_p069_fig07.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |

#### 부품 지식 (Component Knowledge)

부품을 더 잘 이해하고 활용하기 위해 기본 특성을 알아봅시다.

##### LED 바 그래프 (LED Bar Graph)

LED 바 그래프는 10개의 LED를 하나의 작은 부품 안에 통합한 모듈입니다. 바닥에 있는 두 줄의 핀은 앞서 사용한 단일 LED와 마찬가지로 각각의 LED에 대응하도록 쌍을 이루고 있습니다.

![LED 바 그래프 실물](Tutorial_KR_images/ch05_p070_fig01.png) ![LED 바 그래프 내부 회로](Tutorial_KR_images/ch05_p070_fig02.png)

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 5.1 회로도](Tutorial_KR_images/ch05_p071_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

> **참고:** 프로젝트가 정상적으로 켜지지 않으면 LED 바 그래프를 **180° 회전**시켜 다시 꽂아 보세요(극성 방향이 반대일 수 있습니다).

![Project 5.1 하드웨어 연결도](Tutorial_KR_images/ch05_p071_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/05.1_FlowingLight01` | `FlowingLight01.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 5.1 블록 코드 1](Tutorial_KR_images/ch05_p072_fig01.png)
![Project 5.1 블록 코드 2](Tutorial_KR_images/shared_10_xref894.png)
![Project 5.1 블록 코드 3](Tutorial_KR_images/shared_11_xref895.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드합니다. 프로그램이 실행되면 LED가 왼쪽에서 오른쪽으로 차례대로 켜지며, 이 과정이 반복되어 물이 흐르는 듯한 움직임을 구현합니다.

코드에서는 먼저 micro:bit의 내장 LED 화면을 꺼야 합니다(그래야 내장 LED 화면과 공유하는 GPIO 핀들을 외부 출력 용도로 재사용할 수 있습니다).

![LED 화면 끄기 블록](Tutorial_KR_images/ch05_p073_fig01.png)

한 번에 1개의 핀만 하이 레벨(`1`)로 설정하고 나머지 9개 핀은 로우 레벨(`0`)로 설정하는 동작을 10개 핀 모두에 차례대로 수행합니다.

![10개 핀 순차 제어 블록 1](Tutorial_KR_images/ch05_p073_fig04.png)
![10개 핀 순차 제어 블록 2](Tutorial_KR_images/shared_10_xref894.png)
![10개 핀 순차 제어 블록 3](Tutorial_KR_images/shared_11_xref895.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![led enable 블록](Tutorial_KR_images/ch05_p073_fig05.png) | 내장 LED 화면을 켜거나 끕니다. 화면을 끄면 디스플레이와 연결된 GPIO 핀들을 다른 용도로 재사용할 수 있습니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/05.1_FlowingLight01` | `FlowingLight01.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 5.1 Mu 에디터 화면](Tutorial_KR_images/ch05_p074_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드합니다. 프로그램이 실행되면 LED가 왼쪽에서 오른쪽으로 차례대로 켜지고 꺼지는 동작을 반복하여 물이 흐르는 듯한 효과를 냅니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

display.off()
outPin = [pin0, pin1, pin2, pin3, pin4, pin10, pin6, pin7, pin9, pin8]

while True:
    for p in outPin:
        p.write_digital(1)
        sleep(100)
        p.write_digital(0)
        sleep(100)
```

코드에서 먼저 내장 LED 화면을 끕니다(디스플레이와 공유되는 GPIO 핀을 다른 용도로 재사용하기 위함입니다).

```python
display.off()
```

사용할 핀 객체들을 저장하는 리스트(배열)를 정의합니다. (실제 배선 순서에 맞춰 `outPin = [pin0, pin1, pin2, pin3, pin4, pin10, pin6, pin7, pin9, pin8]`로 구성되어 있습니다.)

```python
outPin = [pin0, pin1, pin2, pin3, pin4, pin10, pin6, pin7, pin9, pin8]
```

현재 선택된 핀의 레벨을 100ms 간격으로 켜고 끄면서 차례로 이동하여 흐르는 불빛 효과를 구현합니다.

```python
for p in outPin:
    p.write_digital(1)
    sleep(100)
    p.write_digital(0)
    sleep(100)
```

##### 함수 참고 (Reference)

- **`display.off()`**
  - `off()`를 사용하여 내장 LED 디스플레이를 끕니다(이를 통해 디스플레이에 할당된 GPIO 핀들을 다른 용도로 재사용할 수 있습니다).

---

## Chapter 6 PWM

이 장에서는 LED가 숨 쉬듯이 서서히 밝아졌다 어두워지는 **숨쉬는 LED(Breathing LED)**를 만드는 방법을 배웁니다.

### Project 6.1 숨쉬는 불빛 (Breathing Light)

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Expansion board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M (Jumper F/M) | x2 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 저항 220Ω (Resistor 220Ω) | x1 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |
| LED | x1 | ![LED](Tutorial_KR_images/shared_05_xref747.png) |

#### 회로 지식 (Circuit Knowledge)

먼저 회로를 이용해 LED가 다양한 밝기의 빛을 내도록 제어하는 원리를 배워봅시다.

##### PWM (펄스 폭 변조, Pulse-Width Modulation)

**PWM(Pulse-Width Modulation, 펄스 폭 변조)**은 디지털 신호를 사용하여 아날로그 회로를 제어하는 매우 효과적인 기법입니다. 디지털 프로세서는 아날로그 신호를 직접 출력할 수 없지만, PWM 기술을 사용하면 디지털 신호를 아날로그 신호처럼 변환하여 제어하는 것이 매우 편리해집니다.

PWM 기술은 디지털 핀에서 일정한 주파수의 구형파, 즉 하이 레벨과 로우 레벨이 번갈아 일정 시간 유지되는 신호를 출력합니다. 하이 레벨과 로우 레벨이 한 번씩 출력되는 전체 시간은 보통 일정하며 이를 **주기(Period, $T$)**라고 합니다(주기의 역수가 **주파수(Frequency)**입니다). 하이 레벨이 출력되는 시간은 **펄스 폭(Pulse Width, PW)**이라 하며, 전체 주기($T$) 대비 펄스 폭(PW)의 비율을 백분율로 나타낸 것을 **듀티 사이클(Duty Cycle)**이라고 합니다.

하이 레벨 출력이 길어질수록 듀티 사이클이 커지고, 그에 해당하는 아날로그 등가 전압도 높아집니다. 아래 그림은 하이 레벨이 5V일 때 펄스 폭(듀티 사이클)이 0%에서 100%로 변함에 따라 아날로그 등가 전압이 0V에서 5V 사이로 어떻게 변하는지를 보여줍니다.

![PWM 듀티 사이클(0%~100%)에 따른 아날로그 등가 전압 변화](Tutorial_KR_images/ch06_p077_fig01.png)

PWM 듀티 사이클이 길수록 출력 전력이 커집니다. 이 관계를 이해하면 PWM을 활용해 LED의 밝기나 DC 모터의 속도 등을 정밀하게 제어할 수 있습니다.

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 6.1 회로도](Tutorial_KR_images/ch06_p078_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

회로에 사용하는 핀은 `P0`입니다. LED의 긴 다리(양극)를 저항에 연결하고, 짧은 다리(음극)를 접지(GND)에 연결합니다.

![Project 6.1 하드웨어 연결도](Tutorial_KR_images/ch06_p078_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/06.1_BreathingLight` | `BreathingLight.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 6.1 MakeCode 전체 화면](Tutorial_KR_images/ch06_p079_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드합니다. LED가 점점 밝아졌다가 다시 점점 어두워지는 과정을 반복하며 숨 쉬는 듯한 효과를 냅니다.

`P0` 핀에서 PWM 신호의 값을 `0`에서 `500`까지 증가시킨 뒤, 다시 `500`에서 `0`까지 감소시켜 출력합니다.

![Project 6.1 PWM 반복 출력 블록](Tutorial_KR_images/ch06_p080_fig01.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![analog write pin 블록](Tutorial_KR_images/ch06_p080_fig02.png) | 지정한 핀에 아날로그(PWM) 신호(`0` ~ `1023`)를 출력합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/06.1_BreathingLight` | `BreathingLight.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 6.1 Mu 에디터 화면](Tutorial_KR_images/ch06_p081_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면, LED가 서서히 밝아졌다가 서서히 어두워지는 과정을 반복하며 숨쉬는 효과를 냅니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    for i in range(0, 500, 1):
        pin0.write_analog(i)
        sleep(1)
    for i in range(500, 0, -1):
        pin0.write_analog(i)
        sleep(1)
```

`P0` 핀에서 PWM 신호를 `0`부터 `500`까지 서서히 증가시키며 출력합니다.

```python
for i in range(0, 500, 1):
    pin0.write_analog(i)
    sleep(1)
```

그다음 `500`부터 `0`까지 서서히 감소시키며 출력합니다.

```python
for i in range(500, 0, -1):
    pin0.write_analog(i)
    sleep(1)
```

##### 함수 참고 (Reference)

- **`pin.write_analog(value)`**
  - 지정한 핀에 `value`에 비례하는 듀티 사이클의 PWM 신호를 출력합니다. `value`는 `0`(듀티 사이클 0%)부터 `1023`(듀티 사이클 100%) 사이의 정수 또는 부동소수점 숫자입니다.
  - 자세한 내용: https://microbit-micropython.readthedocs.io/en/latest/pin.html

---

## Chapter 7 RGB LED

이 장에서는 새로운 부품인 **RGB LED**에 대해 배웁니다.

### Project 7.1 단색 조명 (Monochromatic Light)

이 프로젝트에서는 RGB LED를 사용하여 한 가지 색상의 빛을 출력합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| RGB LED | x1 | ![RGB LED](Tutorial_KR_images/ch07_p083_fig05.png) |
| 점퍼선 F/M (Jumper F/M) | x4 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 저항 220Ω (Resistor 220Ω) | x3 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |

#### 부품 지식 (Component Knowledge)

##### RGB LED

RGB LED는 하나의 LED 부품 안에 3개의 LED를 통합한 부품으로, 각각 빨간색(Red), 초록색(Green), 파란색(Blue) 빛을 낼 수 있습니다. 이를 위해 총 **4개의 핀**을 가지고 있습니다(일반 LED와 구별하는 특징이기도 합니다). 가장 긴 핀(1번)은 공통 **양극(Common Anode, +)**이며, 나머지 3개 핀(2, 3, 4번)은 각각 R, G, B LED의 **음극(Cathode, -)**입니다. 아래 그림은 RGB LED의 실물 모습과 회로 기호입니다. RGB LED의 3개 음극(2, 3, 4번 핀)을 제어함으로써 다양한 색상과 밝기의 빛을 낼 수 있습니다.

![RGB LED 실물 핀 배치](Tutorial_KR_images/ch07_p084_fig01.png) ![RGB LED 회로 기호](Tutorial_KR_images/ch07_p084_fig02.png)

빛을 다룰 때 빨간색(Red), 초록색(Green), 파란색(Blue)을 **빛의 삼원색(3 Primary Colors)**이라고 합니다(참고: 물감 등 안료의 삼원색은 빨강, 파랑, 노랑입니다). 이 세 가지 원색의 빛을 서로 다른 밝기로 조합하면 거의 모든 가시광선 색상을 만들어 낼 수 있습니다. 컴퓨터 모니터, 스마트폰 화면의 픽셀, 네온사인 등이 수백만 가지 색상을 표현할 수 있는 것도 바로 이 원리 덕분입니다.

![빛의 삼원색(RGB) 혼합 다이어그램](Tutorial_KR_images/ch07_p084_fig03.png)

3개의 8비트 PWM으로 RGB LED를 제어하면, 이론적으로 각 채널 밝기 조합을 통해 $2^8 \times 2^8 \times 2^8 = 16,777,216$가지(약 1,677만 색)의 색상을 만들어 낼 수 있습니다.

#### 회로 연결 (Circuit)

이 회로에서는 `P2`, `P1`, `P0` 핀을 RGB LED의 세 음극(각각 R, G, B)에 연결합니다.

##### 회로도 (Schematic diagram)

![Project 7.1 회로도](Tutorial_KR_images/ch07_p085_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

RGB LED의 가장 긴 핀(공통 양극)을 전원 **3.3V**에 연결합니다.

![Project 7.1 하드웨어 연결도](Tutorial_KR_images/ch07_p085_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/07.1_RGBLED` | `RGBLED.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 7.1 MakeCode 전체 화면](Tutorial_KR_images/ch07_p086_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면, RGB LED가 **노란색(Yellow)** 빛을 냅니다. 노란색의 RGB 값은 `(255, 255, 0)`입니다.

![RGB 색상 변수 초기값 설정 블록](Tutorial_KR_images/ch07_p086_fig02.png)

이 키트에 포함된 RGB LED는 3개의 LED가 공통 양극(+)을 공유하므로, 각 음극 핀을 **로우 레벨(LOW)** 쪽으로 낮출수록 해당 LED가 밝게 켜집니다. 따라서 `red`, `green`, `blue` 변수의 값(`0`~`255`)을 아날로그 출력 범위인 `1023`~`0`으로 반전 매핑(변환)해야 합니다.

![RGB 0~255 값을 아날로그 1023~0으로 매핑하는 블록](Tutorial_KR_images/shared_12_xref968.png)

변환된 `red`, `green`, `blue` 값을 각각 `P2`, `P1`, `P0` 핀에 출력합니다.

![P2, P1, P0 핀에 아날로그 출력 블록](Tutorial_KR_images/ch07_p087_fig01.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![map 블록](Tutorial_KR_images/ch07_p087_fig02.png) | 한 숫자 범위에 있는 값을 다른 숫자 범위의 값으로 비례 변환(매핑)합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/07.1_RGBLED` | `RGBLED.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 7.1 Mu 에디터 화면](Tutorial_KR_images/ch07_p088_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면 RGB LED가 노란색 빛을 냅니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

def map(value, fromLow, fromHigh, toLow, toHigh):
    return (toHigh - toLow) * (value - fromLow) / (fromHigh - fromLow) + toLow

red = 255
green = 255
blue = 0

red = map(red, 0, 255, 1023, 0)
green = map(green, 0, 255, 1023, 0)
blue = map(blue, 0, 255, 1023, 0)

pin2.write_analog(red)
pin1.write_analog(green)
pin0.write_analog(blue)
```

사용자 정의 `map()` 함수는 한 범위의 값을 다른 범위의 값으로 변환하는 데 사용됩니다.

```python
def map(value, fromLow, fromHigh, toLow, toHigh):
    return (toHigh - toLow) * (value - fromLow) / (fromHigh - fromLow) + toLow
```

노란색의 RGB 값은 `(255, 255, 0)`입니다.

```python
red = 255
green = 255
blue = 0
```

이 키트의 RGB LED는 3개의 LED가 공통 양극(+)을 공유하므로, 음극 핀에 로우 레벨을 출력해야 LED가 켜집니다. 따라서 `red`, `green`, `blue` 변수의 `0`~`255` 범위 값을 `1023`~`0` 범위의 아날로그 신호 값으로 변환합니다.

```python
red = map(red, 0, 255, 1023, 0)
green = map(green, 0, 255, 1023, 0)
blue = map(blue, 0, 255, 1023, 0)
```

변환한 `red`, `green`, `blue` 값을 각각 `P2`, `P1`, `P0` 핀에 출력합니다.

```python
pin2.write_analog(red)
pin1.write_analog(green)
pin0.write_analog(blue)
```

##### 함수 참고 (Reference)

- **`map(value, fromLow, fromHigh, toLow, toHigh)`**
  - 한 범위의 숫자를 다른 범위의 숫자로 변환하는 사용자 정의 함수입니다.
  - 예시: `map(8, 0, 10, 0, 100)`은 `80`을 반환하고, `map(8, 0, 10, 100, 0)`은 `20`을 반환합니다.

---

### Project 7.2 다채로운 조명 (Multicolored Light)

이 프로젝트에서는 RGB LED가 여러 가지 색상으로 부드럽게 변하며 빛나도록 제어합니다.

#### 부품 목록 (Component List)

이전 프로젝트(Project 7.1)와 동일합니다.

#### HSL 색상 모델 (HSL color)

**HSL 색상 모드**는 산업계에서 널리 쓰이는 또 다른 색상 표준입니다. **색상(Hue, H)**, **채도(Saturation, S)**, **명도(Lightness, L)**의 세 가지 채널을 조합하여 다양한 색상을 표현합니다. 이 색상 모드는 인간의 시각으로 인지할 수 있는 거의 모든 색을 포괄하며, 오늘날 가장 널리 사용되는 색상 체계 중 하나입니다.

아래 색상환(Hue circle)에서 보듯이 색상 각도 **0°**는 빨간색(R), **120°**는 초록색(G), **240°**는 파란색(B)을 나타내며, 각 각도가 하나의 색상을 의미합니다. 기본 설정으로 채도(S)를 최대값 `100`으로, 명도(L)를 `50`으로 두면, 색상 각도(H)만 변경해도 색상이 연속적으로 변합니다. 이렇게 HSL 색상 체계에서 구한 색을 RGB 색상 체계로 변환하여 LED의 색을 바꿀 수 있습니다.

![HSL 색상환 (0° 기준)](Tutorial_KR_images/ch07_p090_fig01.png)

#### 회로 연결 (Circuit)

이전 프로젝트(Project 7.1)와 동일합니다.

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/07.2_ColorfulLight` | `ColorfulLight.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 7.2 MakeCode 전체 화면](Tutorial_KR_images/ch07_p091_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면, RGB LED가 다양한 색상을 순차적으로 표현합니다.

HSL 색상 개념에서 살펴보았듯 서로 다른 색상 각도는 서로 다른 색상에 대응합니다. 변수 `index`는 `0`부터 `360`까지 변하는 색상 각도를 나타냅니다.

![index 0~360 반복 블록](Tutorial_KR_images/ch07_p091_fig02.png)

아래 블록은 HSL 색상을 RGB 색상으로 변환하여 현재 색상 각도에 해당하는 RGB 값을 반환하고 변수 `RGBColor`에 저장합니다. 예를 들어 16진수 RGB 값 `0xFF0000`은 빨간색을 의미하며, 상위 8비트 `FF`는 빨간색(R), 가운데 8비트 `00`은 초록색(G), 하위 8비트 `00`은 파란색(B) 채널의 값입니다.

![HSL을 RGBColor로 변환하는 블록](Tutorial_KR_images/ch07_p092_fig01.png)

하위 8비트 값을 `blue` 채널에, 가운데 8비트 값을 `green` 채널에, 상위 8비트 값을 `red` 채널에 각각 분리하여 할당합니다.

![RGBColor에서 R, G, B 채널 분리 블록](Tutorial_KR_images/ch07_p092_fig02.png)

이 키트의 RGB LED는 공통 양극(+) 타입이므로 음극 핀을 로우 레벨로 설정해야 켜집니다. 따라서 `red`, `green`, `blue` 변수의 값(`0`~`255`)을 아날로그 출력 범위(`1023`~`0`)로 변환합니다.

![RGB 0~255 값을 아날로그 1023~0으로 매핑하는 블록](Tutorial_KR_images/shared_12_xref968.png)

10ms마다 변환된 `red`, `green`, `blue` 값을 각각 `P2`, `P1`, `P0` 핀에 출력합니다.

![P2, P1, P0 핀에 10ms 간격으로 출력하는 블록](Tutorial_KR_images/ch07_p092_fig04.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![remainder of 블록](Tutorial_KR_images/ch07_p093_fig01.png) | 나눗셈의 나머지를 구하는 연산 블록입니다. 한 숫자가 다른 숫자로 나누어떨어지지 않을 때 남는 값을 구할 수 있습니다. |
| ![hue saturation luminosity 블록](Tutorial_KR_images/ch07_p093_fig02.png) | HSL 색상 체계를 RGB 색상 체계로 변환하여 현재 색상 각도에 해당하는 RGB 값을 반환합니다. 이 블록은 **Neopixel 확장(Extension)**에 포함되어 있습니다. |

##### 확장 기능 추가 방법 (Extensions)

새 MakeCode 프로젝트에 Neopixel 확장 블록을 추가하려면 다음 단계를 따르세요.

1. 블록 메뉴 하단의 **Advanced(고급)**를 클릭하여 메뉴를 펼칩니다.
2. **Extensions(확장)**를 클릭합니다.

![MakeCode Advanced 및 Extensions 메뉴](Tutorial_KR_images/ch07_p093_fig03.png)

3. 검색창에 `neopixel`을 입력하여 검색합니다.
4. 검색 결과에서 `neopixel` 확장을 클릭하여 추가하면 블록 목록에 **Neopixel** 카테고리가 생성됩니다.

![MakeCode Neopixel 확장 검색 및 추가 단계](Tutorial_KR_images/ch07_p094_extensions_steps.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/07.2_ColorfulLight` | `ColorfulLight.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 7.2 Mu 에디터 화면](Tutorial_KR_images/ch07_p095_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면 RGB LED가 여러 색으로 부드럽게 변합니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

def map(value, fromLow, fromHigh, toLow, toHigh):
    return (toHigh - toLow) * (value - fromLow) / (fromHigh - fromLow) + toLow

def HSL_RGB(degree):
    degree = degree / 360 * 255
    if degree < 85:
        red = 255 - degree * 3
        green = degree * 3
        blue = 0
    elif degree < 170:
        degree = degree - 85
        red = 0
        green = 255 - degree * 3
        blue = degree * 3
    else:
        degree = degree - 170
        red = degree * 3
        green = 0
        blue = 255 - degree * 3
    return red, green, blue

while True:
    for i in range(360):
        red, green, blue = HSL_RGB(i)
        red = map(red, 0, 255, 1023, 0)
        green = map(green, 0, 255, 1023, 0)
        blue = map(blue, 0, 255, 1023, 0)
        pin2.write_analog(red)
        pin1.write_analog(green)
        pin0.write_analog(blue)
        sleep(10)
```

`map()` 함수는 한 범위의 값을 다른 범위의 값으로 변환합니다.

```python
def map(value, fromLow, fromHigh, toLow, toHigh):
    return (toHigh - toLow) * (value - fromLow) / (fromHigh - fromLow) + toLow
```

`HSL_RGB()` 함수는 HSL 색상 체계를 RGB 색상으로 변환하여 현재 색상 각도에 해당하는 `(red, green, blue)` 값을 반환합니다.

```python
def HSL_RGB(degree):
    degree = degree / 360 * 255
    if degree < 85:
        red = 255 - degree * 3
        green = degree * 3
        blue = 0
    elif degree < 170:
        degree = degree - 85
        red = 0
        green = 255 - degree * 3
        blue = degree * 3
    else:
        degree = degree - 170
        red = degree * 3
        green = 0
        blue = 255 - degree * 3
    return red, green, blue
```

360번 반복하면서 0°부터 359°까지의 색상 각도에 해당하는 색을 10ms마다 갱신하여 표시합니다.

```python
while True:
    for i in range(360):
        red, green, blue = HSL_RGB(i)
        red = map(red, 0, 255, 1023, 0)
        green = map(green, 0, 255, 1023, 0)
        blue = map(blue, 0, 255, 1023, 0)
        pin2.write_analog(red)
        pin1.write_analog(green)
        pin0.write_analog(blue)
        sleep(10)
```

##### 함수 참고 (Reference)

- **`HSL_RGB(degree)`**
  - HSL 색상 체계를 RGB 색상 체계로 변환하여 현재 색상 각도에 해당하는 RGB 값을 반환하는 사용자 정의 함수입니다.
  - 예시: `HSL_RGB(0)`은 빨간색에 해당하는 `red=255, green=0, blue=0`을 반환합니다.

---

## Chapter 8 네오픽셀 (Neopixel)

이 장에서는 **Freenove 8 RGB LED 모듈(Neopixel)**에 대해 배웁니다.

### Project 8.1 무지개 물결 조명 (Rainbow Water Light)

이 프로젝트에서는 8개의 RGB LED로 무지개색이 물결치듯 흐르는 조명 효과를 구현합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 점퍼선 F/F (Jumper F/F) | x3 | ![점퍼선 F/F](Tutorial_KR_images/ch08_p098_fig04.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| Freenove 8 RGB LED 모듈 | x1 | ![Freenove 8 RGB LED Module](Tutorial_KR_images/ch08_p098_fig05.png) |

#### 부품 지식 (Component Knowledge)

##### Freenove 8 RGB LED 모듈 (Freenove 8 RGB LED Module)

Freenove 8 RGB LED 모듈의 앞면과 뒷면은 아래 그림과 같습니다. 단 **하나의 데이터 핀**만으로 모듈에 있는 8개의 RGB LED를 모두 개별 제어할 수 있습니다.

![Freenove 8 RGB LED 모듈 앞면](Tutorial_KR_images/ch08_p099_fig02.png) ![Freenove 8 RGB LED 모듈 뒷면](Tutorial_KR_images/ch08_p099_fig01.png)

또한 한 모듈의 `OUT` 핀을 다른 모듈의 `IN` 핀에 직렬로 연결하면 여러 개의 모듈을 동시에 제어할 수도 있습니다. 이 방식을 사용하면 데이터 핀 하나로 8개, 16개, 32개... 이상의 LED를 제어할 수 있습니다.

![여러 Freenove 8 RGB LED 모듈 직렬 연결 방법](Tutorial_KR_images/ch08_p099_daisy_chain.png)

##### 핀 설명 (Pin description)

| (IN) 기호 | 기능 | (OUT) 기호 | 기능 |
| :---: | :--- | :---: | :--- |
| `S` | 입력 제어 신호 (Input control signal) | `S` | 출력 제어 신호 (Output control signal) |
| `V` | 전원 공급 핀 (+3.5V ~ 5.5V) | `V` | 전원 공급 핀 (+3.5V ~ 5.5V) |
| `G` | 접지 (GND) | `G` | 접지 (GND) |

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 8.1 회로도](Tutorial_KR_images/ch08_p100_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

> **주의:** Freenove 8 RGB LED 모듈은 **5V 전원**이 필요합니다. 배선에 주의하고, 확장 보드의 USB 전원 포트에도 두 번째 USB 케이블을 연결해 컴퓨터로부터 5V 전원을 공급하세요.

![Project 8.1 하드웨어 연결도](Tutorial_KR_images/ch08_p100_hardware.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/08.1_Neopixel` | `Neopixel.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 8.1 MakeCode 전체 화면](Tutorial_KR_images/ch08_p101_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면 무지개 물결 조명 효과를 볼 수 있습니다.

`on start`(시작할 때) 블록에서 데이터 핀 번호(`P0`), LED 개수(`8`), 그리고 LED 타입(`RGB (GRB format)`)을 설정합니다.

![Neopixel 초기화 블록](Tutorial_KR_images/ch08_p101_fig02.png)

`0`~`360` 반복문 안에서 인접한 두 LED 사이의 색상(Hue) 각도 차이를 `45°`로 설정합니다. 기준 색상이 변함에 따라 각 LED가 이전 LED의 색상을 이어받으며, 프로그램이 HSL 색상을 RGB 값으로 변환해 각 LED에 출력함으로써 무지개 물결 조명 효과를 만들어냅니다.

![무지개 물결 반복 블록](Tutorial_KR_images/ch08_p101_fig03.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![set strip to NeoPixel 블록](Tutorial_KR_images/ch08_p102_fig01.png) | 데이터 핀, LED 개수 및 LED 형식(타입)을 설정합니다. |
| ![set pixel color 블록](Tutorial_KR_images/ch08_p102_fig02.png) | 지정한 위치의 LED 색상을 설정합니다. |
| ![strip show 블록](Tutorial_KR_images/ch08_p102_fig03.png) | 설정된 색상을 실제 LED에 반영하여 켭니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/08.1_Neopixel` | `Neopixel.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 8.1 Mu 에디터 화면](Tutorial_KR_images/ch08_p103_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면 무지개 물결 조명이 동작합니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *
import neopixel

np = neopixel.NeoPixel(pin0, 8)

def HSL_RGB(degree):
    degree = degree / 360 * 255
    if degree < 85:
        red = 255 - degree * 3
        green = degree * 3
        blue = 0
    elif degree < 170:
        degree = degree - 85
        red = 0
        green = 255 - degree * 3
        blue = degree * 3
    else:
        degree = degree - 170
        red = degree * 3
        green = 0
        blue = 255 - degree * 3
    return int(red), int(green), int(blue)

while True:
    for value in range(0, 360, 5):
        for i in range(8):
            value = value + i * 45
            if value > 360:
                value = value - 360
            red, green, blue = HSL_RGB(value)
            np[i] = (red, green, blue)
        np.show()
```

데이터 핀(`pin0`)과 LED 개수(`8`)를 지정해 NeoPixel 객체를 초기화합니다.

```python
np = neopixel.NeoPixel(pin0, 8)
```

사용자 정의 `HSL_RGB()` 함수는 HSL 색상을 RGB 색상으로 변환하여 현재 색상 각도에 해당하는 정수형 `(red, green, blue)` 값을 반환합니다.

```python
def HSL_RGB(degree):
    degree = degree / 360 * 255
    if degree < 85:
        red = 255 - degree * 3
        green = degree * 3
        blue = 0
    elif degree < 170:
        degree = degree - 85
        red = 0
        green = 255 - degree * 3
        blue = degree * 3
    else:
        degree = degree - 170
        red = degree * 3
        green = 0
        blue = 255 - degree * 3
    return int(red), int(green), int(blue)
```

`0`~`360` 반복문 안에서 각 LED 사이의 색상 차이를 `45°`로 두고, 색상이 변할 때마다 HSL을 RGB로 변환하여 8개의 LED에 값을 설정한 뒤 `np.show()`로 출력하여 무지개 물결 효과를 구현합니다.

```python
while True:
    for value in range(0, 360, 5):
        for i in range(8):
            value = value + i * 45
            if value > 360:
                value = value - 360
            red, green, blue = HSL_RGB(value)
            np[i] = (red, green, blue)
        np.show()
```

##### 함수 참고 (Reference)

- **`neopixel.NeoPixel(pin, n)`**
  - 지정한 `pin`을 통해 제어할 `n`개의 네오픽셀 LED 스트립을 새로 초기화합니다.
- **`show()`**
  - 픽셀 상태를 실제 LED에 출력합니다. 색상 변경 사항이 눈에 보이도록 하려면 반드시 이 메서드를 호출해야 합니다.
- **`np[i]`**
  - 파이썬 리스트처럼 인덱싱하여 `i`번째 픽셀의 RGB 튜플 `(R, G, B)`을 설정합니다.

---

## Chapter 9 부저 (Buzzer)

이 장에서는 부저(Buzzer)와 부저로 소리를 내는 방법에 대해 배웁니다. 부저에는 **능동 부저(Active buzzer)**와 **수동 부저(Passive buzzer)**의 두 가지 종류가 있습니다.

### 부저 및 트랜지스터 부품 지식 (Component Knowledge)

#### 트랜지스터 (Transistor)

부저는 소비 전류가 비교적 크기 때문에 micro:bit(원문 표기: RPi)의 GPIO 출력 능력만으로는 부저 동작에 필요한 전력을 충분히 공급할 수 없습니다. 따라서 전류를 증폭하기 위해 **NPN 트랜지스터**가 필요합니다.

트랜지스터(정식 명칭: 반도체 트랜지스터, Semiconductor Transistor)는 전류를 제어하는 반도체 소자입니다(전자식 **증폭 또는 스위치 장치**라고 생각하면 됩니다). 트랜지스터는 약한 신호를 증폭하거나 스위치처럼 동작하는 데 사용됩니다. 트랜지스터에는 **베이스(Base, b)**, **컬렉터(Collector, c)**, **이미터(Emitter, e)**의 세 전극(핀)이 있습니다.

`b-e` 사이에 전류가 흐르면 `c-e` 사이에는 그보다 몇 배 더 큰 전류가 흐르게 되며(트랜지스터 증폭 작용), 이 영역에서 트랜지스터는 증폭기로 동작합니다. `b-e` 사이의 전류가 일정 수준을 초과하면 `c-e`의 출력 전류가 포화 상태에 도달하며, 이때 트랜지스터는 **포화 영역(Saturation region)**에서 스위치처럼 동작합니다. 트랜지스터에는 아래 그림과 같이 **PNP**와 **NPN** 두 종류가 있습니다.

| PNP 트랜지스터 | NPN 트랜지스터 |
| :---: | :---: |
| ![PNP 트랜지스터](Tutorial_KR_images/ch09_p106_fig01.png) | ![NPN 트랜지스터](Tutorial_KR_images/ch09_p106_fig02.png) |

> **참고:** 본 키트에서 **PNP 트랜지스터**에는 **`8550`**, **NPN 트랜지스터**에는 **`8050`**이라고 표기되어 있습니다.

이러한 특성 덕분에 트랜지스터는 디지털 회로에서 스위치로 매우 자주 사용됩니다. 마이크로컨트롤러의 출력 전류 용량은 매우 약하므로, 더 큰 전류가 필요한 부품을 구동할 때 트랜지스터로 전류를 증폭하여 사용합니다.

#### 부저 (Buzzer)

부저는 소리를 내는 오디오 부품으로, 계산기, 전자 알람 시계, 자동차 고장 경고등 등 다양한 전자 기기에 널리 쓰입니다. 부저에는 **능동 부저(Active buzzer)**와 **수동 부저(Passive buzzer)** 두 종류가 있습니다.

- **능동 부저(Active buzzer):** 내부에 발진 회로(Oscillator)가 들어 있어 전원만 공급하면 바로 소리가 납니다.
- **수동 부저(Passive buzzer):** 내부에 발진기가 없어 소리를 내기 위해 외부 발진 신호(보통 다양한 주파수의 PWM 신호)를 인가해야 합니다.

| 능동 부저 (Active buzzer) | 수동 부저 (Passive buzzer) |
| :---: | :---: |
| ![능동 부저](Tutorial_KR_images/ch09_p107_fig01.png) | ![수동 부저 실물](Tutorial_KR_images/ch09_p107_fig02.png) ![수동 부저 기호](Tutorial_KR_images/ch09_p107_fig03.png) |
| *(능동 부저 상단에는 흰색 스티커 라벨이 붙어 있습니다)* | |

능동 부저는 사용하기 간편하지만 일반적으로 고정된 한 가지 주파수의 소리만 냅니다. 반면 수동 부저는 소리를 내기 위해 외부 구동 신호가 필요하지만, 주파수를 제어하여 다양한 음높이의 멜로디를 연주할 수 있습니다. 이 키트에 포함된 수동 부저의 공진 주파수는 **2kHz**이며, 2kHz 주파수에서 가장 큰 소리를 냅니다.

부저는 동작할 때 큰 전류가 필요하므로 일반적으로 마이크로컨트롤러 핀으로 직접 구동할 수 없습니다. micro:bit로 부저를 제어하기 위해 트랜지스터를 사용하여 간접적으로 구동합니다.

**NPN 트랜지스터**로 부저를 구동할 때는 주로 아래 방식을 사용합니다. GPIO가 **하이 레벨(High)**을 출력하면 저항 R1을 통해 전류가 흘러 트랜지스터가 도통되고 부저에서 소리가 납니다. GPIO가 **로우 레벨(Low)**을 출력하면 R1에 전류가 흐르지 않아 트랜지스터가 차단되고 부저 소리가 멈춥니다.

![NPN 트랜지스터 부저 구동 회로](Tutorial_KR_images/ch09_p108_fig01.png)

**PNP 트랜지스터**로 부저를 구동할 때는 동작이 반대가 됩니다. GPIO가 **로우 레벨(Low)**을 출력하면 R1을 통해 전류가 흘러 트랜지스터가 도통되고 부저에서 소리가 나며, GPIO가 **하이 레벨(High)**을 출력하면 트랜지스터가 차단되어 소리가 멈춥니다. 아래는 PNP 트랜지스터로 부저를 구동하는 회로도입니다.

![PNP 트랜지스터 부저 구동 회로](Tutorial_KR_images/ch09_p108_fig02.png)

#### 능동 부저와 수동 부저 구별 방법

1. 일반적으로 능동 부저는 소리가 나오는 구멍 위에 흰색 보호 라벨(스티커)이 붙어 있습니다(예외인 제품도 있습니다).
2. 능동 부저는 내부에 여러 회로와 발진 소자가 들어 있어 제조 구조가 더 복잡하며, 보통 밑면이 검은색 방수 수지(에폭시)로 밀봉되어 핀만 노출되어 있습니다. 반면 수동 부저는 밑면에 밀봉 코팅이 없어 핀이 꽂힌 바닥면을 보면 녹색 회로 기판(PCB)이나 코일, 영구 자석 등이 보입니다.

| 능동 부저 밑면 (검은색 밀봉) | 수동 부저 밑면 (회로 기판 노출) |
| :---: | :---: |
| ![능동 부저 밑면](Tutorial_KR_images/ch09_p109_fig01.png) | ![수동 부저 밑면](Tutorial_KR_images/ch09_p109_fig02.png) |

---

### Project 9.1 능동 부저 (Active Buzzer)

이 프로젝트에서는 능동 부저를 사용하여 일정한 패턴의 경고음(비프음)을 울립니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M | x3 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 M/M | x1 | ![점퍼선 M/M](Tutorial_KR_images/shared_08_xref769.png) |
| NPN(8050) 트랜지스터 | x1 | ![NPN 8050 트랜지스터](Tutorial_KR_images/shared_13_xref1096.png) |
| 저항 1kΩ | x1 | ![저항 1kΩ](Tutorial_KR_images/shared_09_xref817.png) |
| 능동 부저 (Active buzzer) | x1 | ![능동 부저](Tutorial_KR_images/shared_14_xref1098.png) |

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 9.1 회로도](Tutorial_KR_images/shared_15_xref1102.png)

##### 하드웨어 연결도 (Hardware connection — 능동 부저 사용)

![Project 9.1 하드웨어 연결도](Tutorial_KR_images/shared_16_xref1103.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/09.1_ActiveBuzzer` | `ActiveBuzzer.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 9.1 MakeCode 전체 화면](Tutorial_KR_images/ch09_p112_fig01.png)

회로 연결을 확인한 뒤 코드를 micro:bit에 다운로드하면 브레드보드의 능동 부저가 소리를 냅니다.

반복문 안에서 `P0` 핀에 하이 레벨(`1`)을 출력해 부저를 울리고 100ms 대기한 뒤, 로우 레벨(`0`)을 출력해 부저를 멈추고 100ms 대기하는 동작을 4회 반복합니다. 반복문이 끝나면 500ms 대기한 후 다시 반복합니다.

![Project 9.1 반복 비프음 블록](Tutorial_KR_images/ch09_p112_fig02.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/09.1_ActiveBuzzer` | `ActiveBuzzer.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 9.1 Mu 에디터 화면](Tutorial_KR_images/ch09_p113_fig01.png)

회로 연결을 확인한 뒤 코드를 micro:bit에 다운로드하면 브레드보드의 부저가 소리를 냅니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    for i in range(4):
        pin0.write_digital(1)
        sleep(100)
        pin0.write_digital(0)
        sleep(100)
    sleep(500)
```

`for` 반복문 안에서 `P0`에 하이 레벨을 출력하여 부저를 울리고 100ms 대기한 뒤, 로우 레벨을 출력하여 부저를 멈추고 100ms 대기합니다. 4회 반복이 끝나면 500ms 대기합니다.

```python
while True:
    for i in range(4):
        pin0.write_digital(1)
        sleep(100)
        pin0.write_digital(0)
        sleep(100)
    sleep(500)
```

---

### Project 9.2 생일 축하 멜로디 (Happy Birthday Melody)

이 프로젝트에서는 **수동 부저(Passive buzzer)**를 사용하여 생일 축하 멜로디를 연주합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M | x3 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 M/M | x1 | ![점퍼선 M/M](Tutorial_KR_images/shared_08_xref769.png) |
| NPN(8050) 트랜지스터 | x1 | ![NPN 8050 트랜지스터](Tutorial_KR_images/shared_13_xref1096.png) |
| 저항 1kΩ | x1 | ![저항 1kΩ](Tutorial_KR_images/shared_09_xref817.png) |
| 수동 부저 (Passive buzzer) | x1 | ![수동 부저](Tutorial_KR_images/shared_14_xref1098.png) |

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 9.2 회로도](Tutorial_KR_images/shared_15_xref1102.png)

##### 하드웨어 연결도 (Hardware connection — 수동 부저 사용)

> **주의:** Project 9.1과 배선은 동일하지만, 반드시 **수동 부저(Passive buzzer)**를 장착해야 멜로디가 정상적으로 연주됩니다.

![Project 9.2 하드웨어 연결도](Tutorial_KR_images/shared_16_xref1103.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/09.2_Play-a-melody` | `Play-a-melody.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 9.2 MakeCode 전체 화면](Tutorial_KR_images/ch09_p117_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면, 브레드보드의 수동 부저에서 "생일 축하 노래(Happy Birthday)"가 연주됩니다.

`"birthday"` 옆의 작은 삼각형을 클릭해 목록을 펼쳐 다른 내장 멜로디를 선택할 수 있으며, `"once"` 옆의 작은 삼각형을 클릭해 반복 재생 횟수를 변경할 수 있습니다.

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![start melody 블록](Tutorial_KR_images/ch09_p117_fig02.png) | micro:bit의 `P0` 핀을 통해 음악 멜로디를 재생합니다. `start melody` 블록에는 미리 작곡된 다양한 내장 멜로디가 포함되어 있어 원하는 곡을 선택하기만 하면 간편하게 재생할 수 있습니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/09.2_Play-a-melody` | `Play-a-melody.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 9.2 Mu 에디터 화면](Tutorial_KR_images/ch09_p118_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면 브레드보드의 부저에서 "생일 축하 노래"가 연주됩니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *
import music

music.play(music.BIRTHDAY)
```

##### 함수 참고 (Reference)

- **`music.play()`**
  - 음악을 재생할 때 사용합니다. MicroPython에는 매우 다양한 내장 멜로디가 포함되어 있습니다.
  - 자세한 내용: https://microbit-micropython.readthedocs.io/en/latest/tutorials/music.html

---

### Project 9.3 사용자 정의 멜로디 (Custom Melody)

이 프로젝트에서는 수동 부저로 직접 작성한 사용자 정의 멜로디를 연주합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M | x3 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 M/M | x1 | ![점퍼선 M/M](Tutorial_KR_images/shared_08_xref769.png) |
| NPN(8050) 트랜지스터 | x1 | ![NPN 8050 트랜지스터](Tutorial_KR_images/shared_13_xref1096.png) |
| 저항 1kΩ | x1 | ![저항 1kΩ](Tutorial_KR_images/shared_09_xref817.png) |
| 수동 부저 (Passive buzzer) | x1 | ![수동 부저](Tutorial_KR_images/shared_14_xref1098.png) |

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 9.3 회로도](Tutorial_KR_images/shared_15_xref1102.png)

##### 하드웨어 연결도 (Hardware connection — 수동 부저 사용)

![Project 9.3 하드웨어 연결도](Tutorial_KR_images/shared_16_xref1103.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/09.3_Play-a-custom-melody` | `Play-a-custom-melody.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 9.3 MakeCode 전체 화면](Tutorial_KR_images/ch09_p121_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면, 브레드보드의 수동 부저에서 사용자 정의 멜로디가 연주됩니다.

`tune` 배열(리스트)에는 사용자 정의 멜로디가 저장되며, 배열의 각 요소는 **음표(Note)**와 **박자(Beat)** 정보를 담고 있습니다. 예를 들어 `"A1:4"`는 **1옥타브의 A(라) 음**을 **4틱(duration 4) 동안** 연주하라는 뜻입니다.

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/09.3_Play-a-custom-melody` | `Play-a-custom-melody.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 9.3 Mu 에디터 화면](Tutorial_KR_images/ch09_p122_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하면 브레드보드의 부저에서 사용자 정의 멜로디가 연주됩니다.

`tune` 리스트는 사용자 정의 멜로디를 저장하며, 각 요소는 음표와 박자를 포함합니다. 예를 들어 `"A1:4"`는 1옥타브의 A 음을 길이 4만큼 연주한다는 의미입니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *
import music

tune = ["C4:4", "D4:4", "E4:4", "C4:4", "C4:4", "D4:4", "E4:4", "C4:4",
        "E4:4", "F4:4", "G4:8", "E4:4", "F4:4", "G4:8"]
music.play(tune)
```

---

## Chapter 10 시리얼 통신 (Serial Communication)

이 장에서는 시리얼 포트(Serial port)를 사용하는 방법을 배웁니다.

### Project 10.1 데이터 표시하기 (Display the Data)

이 프로젝트에서는 시리얼 포트를 통해 데이터를 전송하고 PC 화면에 표시합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |

#### 회로 연결 (Circuit)

micro USB 케이블을 사용하여 micro:bit와 PC를 연결합니다.

##### 하드웨어 연결도 (Hardware connection)

![Project 10.1 USB 연결도](Tutorial_KR_images/ch10_p123_usb_connect.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/10.1_SerialPort` | `SerialPort.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 10.1 MakeCode 전체 화면](Tutorial_KR_images/ch10_p124_fig01.png)

연결 상태를 확인하고 코드를 micro:bit에 다운로드한 뒤, 아래 그림처럼 시리얼 콘솔(`Show console Device`)을 엽니다.

![MakeCode 시리얼 콘솔(Show console Device) 열기](Tutorial_KR_images/ch10_p124_console_device.png)

시리얼 콘솔 화면에서 micro:bit가 전송하는 데이터를 실시간으로 확인할 수 있습니다.

![MakeCode 시리얼 콘솔 그래프 출력](Tutorial_KR_images/ch10_p125_fig01.png)
![MakeCode 시리얼 콘솔 텍스트 출력](Tutorial_KR_images/ch10_p125_fig02.png)

1초마다 변수 `number`의 값이 1씩 증가하며, 새로운 값이 시리얼 포트로 전송됩니다.

![1초마다 number 증가 및 시리얼 출력 블록](Tutorial_KR_images/ch10_p125_fig03.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![serial write value 블록](Tutorial_KR_images/ch10_p125_fig04.png) | `이름:값` 쌍(`name:value`)과 줄바꿈 문자(`\r\n`)를 시리얼 포트로 출력합니다. |
| ![change variable by 블록](Tutorial_KR_images/ch10_p125_fig05.png) | 변수의 값을 지정한 크기만큼 증가시킵니다. 덧셈 대입 연산(`+=`)에 해당합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/10.1_SerialPort` | `SerialPort.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 10.1 Mu 에디터 화면](Tutorial_KR_images/ch10_p126_fig01.png)

연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드합니다.

프로그램 다운로드가 완료되면 아래 그림과 같이 Mu 에디터 상단의 **REPL** 버튼을 클릭합니다.

![Mu 에디터 REPL 버튼 클릭](Tutorial_KR_images/ch10_p126_mu_repl.png)

그런 다음 micro:bit 뒷면에 있는 **리셋(Reset) 버튼**을 누르면 값이 증가하며 출력되는 것을 볼 수 있습니다.

![Mu 에디터 REPL 시리얼 출력 결과](Tutorial_KR_images/ch10_p127_fig01.png)

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *
import utime

number = 0
while True:
    uart.write('Counter: ' + str(number) + "\r\n")
    sleep(1000)
    number = number + 1
```

1초마다 변수 `number`의 값이 1씩 증가하고, 새로운 값이 시리얼 포트로 전송됩니다. 여기서 `"\r\n"`은 줄바꿈(개행)을 의미합니다.

```python
uart.write('Counter: ' + str(number) + "\r\n")
sleep(1000)
number = number + 1
```

##### 함수 참고 (Reference)

- **`uart.write(x)`**
  - 버퍼 데이터를 시리얼 버스로 출력합니다. 인자로 `bytes` 객체나 문자열(`str`)을 전달할 수 있습니다.
  - 자세한 내용: https://microbit-micropython.readthedocs.io/en/latest/uart.html

사용 예시:

```python
uart.write('hello world')
uart.write(b'hello world')
uart.write(bytes([1, 2, 3]))
```
