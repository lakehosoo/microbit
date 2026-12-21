# micro:bit 튜토리얼 한글판 (Chapter 17 ~ 끝)

> 원문: `Tutorial.pdf` (Freenove Ultimate Starter Kit for micro:bit, p.199 ~ p.272 / 인쇄 페이지 193 ~ 266)

---

## 목차

- [Chapter 17 조이스틱 (Joystick)](#chapter-17-조이스틱-joystick)
  - [Project 17.1 조이스틱 데이터 표시하기 (Displaying Joystick Data)](#project-171-조이스틱-데이터-표시하기-displaying-joystick-data)
  - [Project 17.2 방향 표시하기 (Showing Direction)](#project-172-방향-표시하기-showing-direction)
- [Chapter 18 74HC595와 LED 바 그래프 (74HC595 and LED Bar Graph)](#chapter-18-74hc595와-led-바-그래프-74hc595-and-led-bar-graph)
  - [Project 18.1 흐르는 물결 조명 (Flowing Water Light)](#project-181-흐르는-물결-조명-flowing-water-light)
- [Chapter 19 74HC595와 7세그먼트 디스플레이 (74HC595 and 7-segment display)](#chapter-19-74hc595와-7세그먼트-디스플레이-74hc595-and-7-segment-display)
  - [Project 19.1 7세그먼트 디스플레이 (7-segment display)](#project-191-7세그먼트-디스플레이-7-segment-display)
- [Chapter 20 LCD1602](#chapter-20-lcd1602)
  - [Project 20.1 I2C LCD1602](#project-201-i2c-lcd1602)
- [Chapter 21 모터 (Motor)](#chapter-21-모터-motor)
  - [Project 21.1 가변저항과 모터 (Potentiometer & Motor)](#project-211-가변저항과-모터-potentiometer--motor)
- [Chapter 22 서보 모터 (Servo)](#chapter-22-서보-모터-servo)
  - [Project 22.1 스윕 동작 (Sweep)](#project-221-스윕-동작-sweep)
  - [Project 22.2 노브 제어 (Knob)](#project-222-노브-제어-knob)
- [Chapter 23 초음파 거리 측정 (Ultrasonic Ranging)](#chapter-23-초음파-거리-측정-ultrasonic-ranging)
  - [Project 23.1 초음파 거리 측정 (Ultrasonic Ranging)](#project-231-초음파-거리-측정-ultrasonic-ranging)
- [마치며 (What's Next?)](#마치며-whats-next)

---

## Chapter 17 조이스틱 (Joystick)

앞선 장에서 회전형 가변저항을 사용하는 방법을 배웠습니다. 이번 장에서는 회전형 가변저항과 동일한 원리로 동작하는 전자 모듈인 **조이스틱(Joystick)**에 대해 배웁니다.

### Project 17.1 조이스틱 데이터 표시하기 (Displaying Joystick Data)

이 프로젝트에서는 조이스틱의 출력 데이터를 읽어 시리얼 콘솔에 표시합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 조이스틱 (Joystick) | x1 | ![조이스틱](Tutorial_KR_images/ch17_p199_fig03.png) |
| 점퍼선 F/F | x4 | ![점퍼선 F/F](Tutorial_KR_images/ch03_p051_fig03.png) |
| 점퍼선 F/M | x3 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 저항 10kΩ | x1 | ![저항 10kΩ](Tutorial_KR_images/shared_09_xref817.png) |

#### 부품 지식 (Component Knowledge)

##### 조이스틱 (Joystick)

조이스틱은 손가락으로 조작하는 입력 센서로, 게임패드나 리모컨 등에서 흔히 볼 수 있습니다. 2차원 평면상의 방향을 제어하기 위해 두 축(**X축과 Y축**)의 입력을 동시에 받을 수 있으며, 조이스틱을 **아래로 누르는 동작(Z축/버튼)**까지 총 세 방향의 입력을 지원합니다.

![조이스틱 외형 및 핀 배치](Tutorial_KR_images/ch17_p200_joystick_pins.png)

조이스틱 모듈 내부에는 서로 90° 각도로 배치된 **2개의 회전형 가변저항**이 들어 있어 두 방향의 움직임을 동시에 감지할 수 있으며, 수직 축(Z축)에는 사용자가 조이스틱을 눌렀는지 감지하는 **푸시 버튼 스위치**가 내장되어 있습니다.

![조이스틱 내부 회로도](Tutorial_KR_images/ch17_p200_fig02.png)

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 17.1 회로도](Tutorial_KR_images/ch17_p201_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 17.1 하드웨어 연결도](Tutorial_KR_images/ch17_p201_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/17.1_DisplayJoystickData` | `DisplayJoystickData.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 17.1 MakeCode 전체 화면](Tutorial_KR_images/ch17_p202_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드한 뒤 시리얼 콘솔을 열면, 아래와 같이 조이스틱의 X, Y, Z 데이터를 확인할 수 있습니다.

![조이스틱 시리얼 콘솔 그래프](Tutorial_KR_images/ch17_p202_fig02.png)
![조이스틱 시리얼 콘솔 텍스트](Tutorial_KR_images/ch17_p203_fig01.png)

`P1`과 `P2` 핀의 아날로그 전압값(Y, X축)과 `P0` 핀의 디지털 값(Z축 버튼)을 읽어 500ms마다 시리얼 포트로 출력합니다.

![조이스틱 3축 읽기 및 500ms 간격 출력 블록](Tutorial_KR_images/ch17_p203_fig02.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/17.1_DisplayJoystickData` | `DisplayJoystickData.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 17.1 Mu 에디터 화면](Tutorial_KR_images/ch17_p204_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드합니다. **REPL**을 클릭한 뒤 micro:bit 리셋 버튼을 누르면 아래와 같이 조이스틱 데이터가 출력됩니다.

![Mu 에디터 REPL 조이스틱 출력 결과](Tutorial_KR_images/ch17_p204_fig02.png)

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    xVal = pin2.read_analog()
    yVal = pin1.read_analog()
    zVal = pin0.read_digital()
    print(xVal, yVal, zVal)
    sleep(500)
```

`P2`, `P1` 핀에서 X, Y축 아날로그 값을, `P0` 핀에서 Z축 디지털 버튼 상태를 읽습니다.

```python
xVal = pin2.read_analog()
yVal = pin1.read_analog()
zVal = pin0.read_digital()
```

읽어온 데이터를 500ms마다 출력합니다.

```python
print(xVal, yVal, zVal)
sleep(500)
```

---

### Project 17.2 방향 표시하기 (Showing Direction)

이 프로젝트에서는 조이스틱을 기울인 방향(8방향)과 눌렀을 때(원형 아이콘)를 micro:bit의 LED 도트 매트릭스에 화살표로 표시합니다.

![조이스틱 방향별 LED 매트릭스 화살표 대응표](Tutorial_KR_images/ch17_p205_direction_table.png)

#### 부품 목록 (Component List)

이전 프로젝트(Project 17.1)와 동일합니다.

#### 회로 연결 (Circuit)

이전 프로젝트(Project 17.1)와 동일합니다.

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/17.2_Joystick` | `Joystick.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 17.2 MakeCode 전체 화면 1](Tutorial_KR_images/ch17_p206_fig01.png)
![Project 17.2 MakeCode 전체 화면 2](Tutorial_KR_images/ch17_p207_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드하면 조이스틱의 조작 방향이 LED 도트 매트릭스에 화살표로 표시됩니다.

먼저 X, Y, Z 세 방향의 값을 읽어 변수에 저장합니다.

![X, Y, Z 값 읽기 블록](Tutorial_KR_images/ch17_p207_fig02.png)

읽어온 X, Y, Z 값의 범위에 따라 해당하는 방향의 화살표(또는 버튼 눌림 시 원형 아이콘)를 화면에 표시합니다.

![방향 조건 분기 블록 1](Tutorial_KR_images/ch17_p208_fig01.png)
![방향 조건 분기 블록 2](Tutorial_KR_images/ch17_p208_fig02.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/17.2_Joystick` | `Joystick.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 17.2 Mu 에디터 화면](Tutorial_KR_images/ch17_p209_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드하면 조이스틱 방향이 LED 매트릭스에 표시됩니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

circle = Image("09900:"
               "90090:"
               "90090:"
               "90090:"
               "09900")

while True:
    xVal = pin2.read_analog()
    yVal = pin1.read_analog()
    zVal = pin0.read_digital()
    if zVal == 0:
        display.clear()
        display.show(circle)
    elif xVal < 450 and yVal < 650 and yVal > 450:
        display.clear()
        display.show(Image.ARROW_N)
    elif xVal > 650 and yVal < 650 and yVal > 450:
        display.clear()
        display.show(Image.ARROW_S)
    elif yVal > 650 and xVal < 650 and xVal > 450:
        display.clear()
        display.show(Image.ARROW_W)
    elif yVal < 450 and xVal < 650 and xVal > 450:
        display.clear()
        display.show(Image.ARROW_E)
    elif xVal < 450 and yVal > 650:
        display.clear()
        display.show(Image.ARROW_NW)
    elif xVal < 450 and yVal < 450:
        display.clear()
        display.show(Image.ARROW_NE)
    elif xVal > 650 and yVal > 650:
        display.clear()
        display.show(Image.ARROW_SW)
    elif xVal > 650 and yVal < 450:
        display.clear()
        display.show(Image.ARROW_SE)
    else:
        display.clear()
```

조이스틱 버튼을 눌렀을 때 표시할 사용자 정의 원형(`"0"` 모양) 이미지를 정의합니다.

```python
circle = Image("09900:"
               "90090:"
               "90090:"
               "90090:"
               "09900")
```

X, Y, Z 세 방향의 입력값을 읽은 뒤, Z 버튼이 눌렸거나(`zVal == 0`) X/Y 값이 중앙 구간(`450`~`650`)을 벗어났을 때 해당 방향의 화살표 이미지를 출력합니다.

---

## Chapter 18 74HC595와 LED 바 그래프 (74HC595 and LED Bar Graph)

이 장에서는 새로운 부품인 **74HC595 시프트 레지스터 IC**에 대해 배웁니다.

### Project 18.1 흐르는 물결 조명 (Flowing Water Light)

이 프로젝트에서는 74HC595 칩과 LED 바 그래프를 조합하여 적은 수의 GPIO 핀만으로 흐르는 불빛 효과를 구현합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M | x5 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 M/M | x11 | ![점퍼선 M/M](Tutorial_KR_images/shared_08_xref769.png) |
| LED 바 그래프 (LED Bar Graph) | x1 | ![LED 바 그래프](Tutorial_KR_images/ch05_p069_fig07.png) |
| 74HC595 | x1 | ![74HC595](Tutorial_KR_images/ch18_p212_fig09.png) |
| 저항 220Ω | x8 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |

#### 부품 지식 (Component Knowledge)

##### 74HC595

**74HC595** 칩은 **직렬(Serial) 데이터를 병렬(Parallel) 데이터로 변환**하는 8비트 시프트 레지스터입니다. 1바이트(8비트)의 직렬 데이터를 받아 8개의 출력 포트(`Q0`~`Q7`)로 각각의 전기적 레벨을 동시에 출력할 수 있습니다. 이 특성을 활용하면 micro:bit(원문 표기: Raspberry Pi)의 I/O 포트를 확장할 수 있으며, **단 3개의 포트만으로 74HC595의 8개 출력 포트를 제어**할 수 있습니다.

![74HC595 핀 배치도](Tutorial_KR_images/ch18_p213_fig01.png)

74HC595의 각 핀 기능은 다음과 같습니다:

| 핀 이름 | 핀 번호 | 설명 |
| :--- | :---: | :--- |
| `Q0` ~ `Q7` | 15, 1 ~ 7 | 병렬 데이터 출력 (Parallel data output) |
| `VCC` | 16 | 전원 양극 (+2V ~ 6V) |
| `GND` | 8 | 전원 음극 (접지) |
| `DS` | 14 | 직렬 데이터 입력 (Serial data input) |
| `OE` | 13 | 출력 활성화(Output Enable). 하이 레벨일 때 `Q0`~`Q7`은 고임피던스 상태, 로우 레벨일 때 출력 모드 |
| `ST_CP` | 12 | 병렬 출력 래치 클럭(Latch). 신호가 상승 에지(Rising edge)일 때 병렬 출력 데이터를 갱신 |
| `SH_CP` | 11 | 직렬 시프트 클럭(Clock). 신호가 상승 에지일 때 직렬 입력 레지스터의 비트를 한 칸 시프트 |
| `MR` | 10 | 마스터 리셋(Master Reset). 로우 레벨일 때 시프트 레지스터 내용을 초기화 |
| `Q7'` | 9 | 직렬 데이터 출력. 여러 개의 74HC595를 직렬로 연쇄 연결할 때 다음 칩의 `DS`에 연결 |

*(자세한 내용은 74HC595 데이터시트를 참고하세요.)*

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 18.1 회로도](Tutorial_KR_images/ch18_p214_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

> **참고:** LED 바 그래프가 켜지지 않으면 LED 바 그래프를 **180° 회전**시켜 다시 꽂아 보세요.

![Project 18.1 하드웨어 연결도](Tutorial_KR_images/ch18_p214_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/18.1_FlowingLight02` | `FlowingLight02.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 18.1 MakeCode 전체 화면](Tutorial_KR_images/ch18_p215_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드하면 LED 불빛이 왼쪽에서 오른쪽으로 순환하며 흐릅니다.

74HC595의 데이터 핀(`DS`)을 `P0`, 래치 핀(`ST_CP`)을 `P1`, 클럭 핀(`SH_CP`)을 `P2`로 설정합니다.

![74HC595 핀 초기화 블록](Tutorial_KR_images/ch18_p216_fig01.png)

`for` 반복문 안에서 숫자 `1`을 왼쪽으로 `index` 비트만큼 시프트한 값을 74HC595에 직렬로 기록하고, `Q0`~`Q7` 병렬 출력으로 LED를 순차 점등시켜 흐르는 불빛을 구현합니다.

![비트 시프트 및 74HC595 직렬 전송 블록](Tutorial_KR_images/ch18_p216_fig02.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![74HC595 핀 설정 블록](Tutorial_KR_images/ch18_p216_fig03.png) | **Freenove 확장 블록**에 포함됩니다. 74HC595의 데이터 핀, 래치 핀, 클럭 핀을 설정합니다. |
| ![74HC595 데이터 쓰기 블록](Tutorial_KR_images/ch18_p216_fig04.png) | **Freenove 확장 블록**에 포함됩니다. `0`~`255` 범위의 데이터를 74HC595에 직렬 기록한 뒤 `Q0`~`Q7`로 병렬 출력합니다. 전송 순서(최상위 비트 MSB 우선 또는 최하위 비트 LSB 우선)를 선택할 수 있습니다. |
| ![비트 이동 블록](Tutorial_KR_images/ch18_p216_fig05.png) | **Freenove 확장 블록**에 포함됩니다. 데이터를 왼쪽(`<<`) 또는 오른쪽(`>>`)으로 `x`비트만큼 이동(시프트)시킵니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/18.1_FlowingLight02` | `FlowingLight02.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 18.1 Mu 에디터 화면](Tutorial_KR_images/ch18_p217_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드하면 LED가 왼쪽에서 오른쪽으로 순환하며 흐릅니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

LSBFIRST = 1
MSBFIRST = 2

# 74HC595 연결 핀 정의
dataPin = pin0   # 74HC595의 DS 핀 (14번 핀)
latchPin = pin1  # 74HC595의 ST_CP 핀 (12번 핀)
clockPin = pin2  # 74HC595의 SH_CP 핀 (11번 핀)

def shiftOut(value, dPin, cPin, order):
    for i in range(8):
        cPin.write_digital(0)
        if order == MSBFIRST:
            flag = value << i & 0x80
            if flag == 0x80:
                dPin.write_digital(1)
            else:
                dPin.write_digital(0)
        else:
            flag = value >> i & 0x01
            if flag == 0x01:
                dPin.write_digital(1)
            else:
                dPin.write_digital(0)
        cPin.write_digital(1)

while True:
    for i in range(8):
        value = 0x01 << i
        latchPin.write_digital(0)
        shiftOut(value, dataPin, clockPin, LSBFIRST)
        latchPin.write_digital(1)
        sleep(500)
```

`shiftOut()` 사용자 정의 함수로 8비트 데이터를 1비트씩 직렬 전송하고, `while True` 루프에서 `0x01 << i`로 비트를 한 칸씩 이동시키며 `latchPin`을 `0 → 1`로 토글하여 `Q0`~`Q7` 출력을 갱신합니다.

##### 함수 및 연산자 참고 (Reference)

- **`shiftOut(value, dPin, cPin, order)`**
  - 74HC595에 8비트 데이터를 직렬로 기록하는 사용자 정의 함수입니다. `value`는 기록할 데이터, `dPin`은 데이터 핀, `cPin`은 클럭 핀, `order`는 비트 전송 순서(`LSBFIRST`: 하위 비트부터, `MSBFIRST`: 상위 비트부터)를 지정합니다.
- **`<<`, `>>` 시프트 연산자**
  - `<<`는 왼쪽 시프트 연산자로 모든 비트를 왼쪽(상위)으로 이동시키고 오른쪽(하위) 빈자리를 `0`으로 채웁니다. 예: 이진수 `0001 1110`을 왼쪽으로 1비트 시프트하면 `0011 1100`, 오른쪽으로 1비트 시프트하면 `0000 1111`이 됩니다.
  - `>>`는 오른쪽 시프트 연산자로 모든 비트를 오른쪽(하위)으로 이동시키고 왼쪽(상위)을 `0`으로 채웁니다.
- **`&` 비트 AND 연산자**
  - 두 이진수의 각 비트에 대해 논리곱(AND) 연산을 수행합니다(`0&0=0`, `0&1=0`, `1&0=0`, `1&1=1`).
  - 예시:
    ```text
    A   = 0011 1100
    B   = 0000 1101
    ---------------
    A&B = 0000 1100
    ```

---

## Chapter 19 74HC595와 7세그먼트 디스플레이 (74HC595 and 7-segment display)

이 장에서는 새로운 부품인 **7세그먼트 디스플레이(7-segment display)**에 대해 배웁니다.

### Project 19.1 7세그먼트 디스플레이 (7-segment display)

이 프로젝트에서는 74HC595 칩과 1자리 7세그먼트 디스플레이를 사용하여 숫자 `0`부터 `9`까지 차례대로 표시합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 1자리 7세그먼트 디스플레이 | x1 | ![7세그먼트 디스플레이](Tutorial_KR_images/ch19_p220_fig06.png) |
| 74HC595 | x1 | ![74HC595](Tutorial_KR_images/ch18_p212_fig09.png) |
| 점퍼선 M/M | x12 | ![점퍼선 M/M](Tutorial_KR_images/shared_08_xref769.png) |
| 점퍼선 F/M | x5 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 저항 220Ω | x8 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |

#### 부품 지식 (Component Knowledge)

##### 1자리 7세그먼트 디스플레이 (1-digit 7-segment display)

7세그먼트 디스플레이는 숫자 `"8"` 모양의 7개 막대와 소수점(DP) 1개, 총 **8개의 LED**로 구성된 디지털 표시 장치입니다. 1자리 7세그먼트 디스플레이에는 **공통 양극(Common Anode)** 타입과 **공통 음극(Common Cathode)** 타입이 있으며, 본 키트에서 사용하는 부품은 **공통 양극(+)**과 개별 음극(-) 구조를 가집니다. 내부 구조와 핀 배치는 아래와 같습니다.

![7세그먼트 외형 및 핀 번호](Tutorial_KR_images/ch19_p221_fig01.png) ![7세그먼트 내부 LED 회로](Tutorial_KR_images/ch19_p221_fig02.png)

위 회로도에서 보듯이 각 LED 세그먼트를 개별적으로 켜고 끄는 조합을 통해 다양한 숫자와 문자를 표시할 수 있습니다. 예를 들어 숫자 **`"0"`**을 표시하려면 7, 6, 4, 2, 1, 9번 핀의 LED 세그먼트를 켜고, 10번과 5번 핀의 LED는 꺼야 합니다.

![숫자 0 표시 예시](Tutorial_KR_images/ch19_p221_fig03.png)

5, 10, 9, 1, 2, 4, 6, 7번 핀에 연결된 LED 상태를 1바이트로 표현할 때, 공통 양극 타입이므로 **`0`이 켜짐(ON)**, **`1`이 꺼짐(OFF)**을 나타냅니다. 따라서 숫자 `0`은 이진수 `11000000`, 즉 16진수 **`0xc0`**로 표현됩니다.

표시할 수 있는 숫자와 16진수 문자의 코드는 다음 표와 같습니다:

| 숫자 / 문자 | 2진수 (Binary) | 16진수 (Hex) | 10진수 (Decimal) |
| :---: | :---: | :---: | :---: |
| `0` | `11000000` | `0xc0` | 192 |
| `1` | `11111001` | `0xf9` | 249 |
| `2` | `10100100` | `0xa4` | 164 |
| `3` | `10110000` | `0xb0` | 176 |
| `4` | `10011001` | `0x99` | 153 |
| `5` | `10010010` | `0x92` | 146 |
| `6` | `10000010` | `0x82` | 130 |
| `7` | `11111000` | `0xf8` | 248 |
| `8` | `10000000` | `0x80` | 128 |
| `9` | `10010000` | `0x90` | 144 |
| `A` | `10001000` | `0x88` | 136 |
| `b` | `10000011` | `0x83` | 131 |
| `C` | `11000110` | `0xc6` | 198 |
| `d` | `10100001` | `0xa1` | 161 |
| `E` | `10000110` | `0x86` | 134 |
| `F` | `10001110` | `0x8e` | 142 |

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 19.1 회로도](Tutorial_KR_images/ch19_p223_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 19.1 하드웨어 연결도](Tutorial_KR_images/ch19_p223_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/19.1_SevenSegmentDisplay` | `SevenSegmentDisplay.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 19.1 MakeCode 전체 화면](Tutorial_KR_images/ch19_p224_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드하면 7세그먼트 디스플레이에 `0, 1, ..., 9`가 차례대로 표시됩니다.

74HC595의 데이터 핀을 `P0`, 래치 핀을 `P1`, 클럭 핀을 `P2`로 설정합니다.

![74HC595 핀 초기화 블록](Tutorial_KR_images/ch19_p225_fig01.png)

`for` 반복문 안에서 500ms마다 숫자를 바꿔가며 `0`부터 `9`까지 차례대로 표시합니다.

![0~9 숫자 순차 표시 블록](Tutorial_KR_images/ch19_p225_fig02.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![7세그먼트 숫자 표시 블록](Tutorial_KR_images/ch19_p225_fig03.png) | **Freenove 확장 블록**에 포함됩니다. 74HC595를 이용해 7세그먼트 디스플레이에 `0`~`F` 숫자 및 문자를 표시합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/19.1_SevenSegmentDisplay` | `SevenSegmentDisplay.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 19.1 Mu 에디터 화면](Tutorial_KR_images/ch19_p226_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드하면 7세그먼트 디스플레이에 `0`부터 `9`까지 순서대로 표시됩니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

number = [0xc0, 0xf9, 0xa4, 0xb0, 0x99, 0x92, 0x82, 0xf8, 0x80, 0x90]
LSBFIRST = 1
MSBFIRST = 2

# 74HC595 연결 핀 정의
dataPin = pin0   # 74HC595의 DS 핀 (14번 핀)
latchPin = pin1  # 74HC595의 ST_CP 핀 (12번 핀)
clockPin = pin2  # 74HC595의 SH_CP 핀 (11번 핀)

def shiftOut(value, dPin, cPin, order):
    for i in range(8):
        cPin.write_digital(0)
        if order == MSBFIRST:
            flag = value << i & 0x80
            if flag == 0x80:
                dPin.write_digital(1)
            else:
                dPin.write_digital(0)
        else:
            flag = value >> i & 0x01
            if flag == 0x01:
                dPin.write_digital(1)
            else:
                dPin.write_digital(0)
        cPin.write_digital(1)

while True:
    for Num in number:
        latchPin.write_digital(0)
        shiftOut(Num, dataPin, clockPin, MSBFIRST)
        latchPin.write_digital(1)
        sleep(500)
```

`number` 리스트에 숫자 `0`~`9`의 16진수 세그먼트 코드를 저장하고, `while True` 루프에서 `shiftOut(..., MSBFIRST)`로 각 숫자의 코드를 74HC595에 전송하여 500ms마다 표시합니다.

---

## Chapter 20 LCD1602

이 장에서는 **LCD1602 캐릭터 디스플레이**에 대해 배웁니다.

### Project 20.1 I2C LCD1602

이 프로젝트에서는 I2C 인터페이스가 탑재된 LCD1602 화면에 현재 주변 온도를 표시합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/F | x4 | ![점퍼선 F/F](Tutorial_KR_images/ch03_p051_fig03.png) |
| LCD1602 (I2C) | x1 | ![LCD1602](Tutorial_KR_images/ch20_p229_fig05.png) |

#### 부품 지식 (Component Knowledge)

##### LCD1602

**LCD1602** 디스플레이는 가로 **16칸 × 세로 2줄**의 문자를 표시할 수 있는 화면으로, 숫자, 영문자, 기호, ASCII 문자 등을 출력할 수 있습니다. 아래는 기본 LCD1602 화면과 16핀 회로도입니다.

![LCD1602 전면](Tutorial_KR_images/ch20_p230_fig01.png) ![LCD1602 16핀 회로도](Tutorial_KR_images/ch20_p230_fig02.png)

**I2C LCD1602**는 LCD1602 뒷면에 I2C 직렬-병렬 변환 모듈을 통합한 제품으로, 단 **4개의 선(VCC, GND, SDA, SCL)**만으로 LCD1602를 간편하게 제어할 수 있습니다.

![I2C LCD1602 뒷면 모듈](Tutorial_KR_images/shared_37_xref1780.png) ![I2C 4핀 커넥터](Tutorial_KR_images/ch20_p230_fig03.png)

이 모듈에 사용된 직렬-병렬 변환 IC 칩은 **PCF8574T**(또는 **PCF8574AT**)이며, 기본 I2C 주소는 **`0x27`**(PCF8574AT의 경우 **`0x3F`**)입니다.

PCF8574 칩 및 모듈 핀 배치도:

![PCF8574 칩 핀 배치도](Tutorial_KR_images/ch20_p231_fig01.png) ![PCF8574 모듈 핀 배치도](Tutorial_KR_images/ch20_p231_fig02.png)

PCF8574 모듈의 핀과 LCD1602의 16개 핀은 다음과 같이 1:1로 내부 연결되어 있습니다.

![PCF8574와 LCD1602 내부 연결도](Tutorial_KR_images/ch20_p231_fig03.png)

덕분에 I2C 인터페이스를 통해 단 4개의 핀만으로 LCD1602의 16핀을 모두 제어할 수 있습니다. 이 프로젝트에서는 I2C LCD1602에 고정 문자열과 실시간 온도 변수를 함께 표시합니다.

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 20.1 회로도](Tutorial_KR_images/ch20_p232_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 20.1 하드웨어 연결도](Tutorial_KR_images/ch20_p232_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/20.1_LCD1602` | `LCD1602.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 20.1 MakeCode 전체 화면](Tutorial_KR_images/ch20_p233_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드하면 LCD 화면에 현재 온도가 표시됩니다.

> **참고 (LCD 명암 조절):** 출고 시기에 따라 두 가지 유형의 LCD1602가 있습니다. 별도 조절이 필요 없는 모델(아래 첫 번째 그림)과 뒷면에 흰색(또는 파란색) 가변저항 노브가 있는 모델(두 번째 그림)입니다. 화면에 아무것도 보이지 않거나 글자가 흐릿하면 뒷면 노브를 천천히 돌려 명암(대비, Contrast)을 맞춰 주세요.

![명암 조절 불필요 LCD1602 모델](Tutorial_KR_images/ch20_p233_fig02.png) ![뒷면 명암 조절 노브 위치](Tutorial_KR_images/ch20_p234_fig01.png)

LCD 초기화 블록에서는 사용 중인 LCD의 I2C 주소(`0x27` 또는 `0x3F`)를 입력하거나, `0`을 입력하면 올바른 I2C 주소를 자동으로 탐색하여 연결합니다.

![LCD 초기화 블록](Tutorial_KR_images/ch20_p234_fig02.png)

현재 환경의 온도를 LCD 화면에 표시합니다.

![온도 문자열 및 숫자 출력 블록](Tutorial_KR_images/ch20_p234_fig03.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![LCD initialize 블록](Tutorial_KR_images/ch20_p234_fig04.png) | LCD를 초기화합니다. I2C 주소(`0x27` 또는 `0x3F`)를 입력하거나 `0`을 입력하면 주소를 자동 검색해 연결합니다. |
| ![LCD ShowNumber 블록](Tutorial_KR_images/ch20_p234_fig05.png) | LCD 화면의 `x`열, `y`행 위치에 숫자를 표시합니다. |
| ![LCD ShowString 블록](Tutorial_KR_images/ch20_p234_fig06.png) | LCD 화면의 `x`열, `y`행 위치에 문자열을 표시합니다. |

##### LCD1602 확장 기능 추가 방법 (Extensions)

새 MakeCode 프로젝트에서 LCD1602 확장 블록을 추가하려면 다음 순서를 따르세요.

1. 블록 메뉴 하단의 **Advanced(고급)** → **Extensions(확장)**를 클릭합니다.

![MakeCode Advanced 및 Extensions 클릭](Tutorial_KR_images/ch20_p235_ext_step12.png)

2. 검색창에 `i2Clcd1602`를 입력하여 검색합니다.

![i2Clcd1602 확장 검색](Tutorial_KR_images/ch20_p235_ext_step3.png)

3. 검색 결과에서 `i2cLCD1602` 카드를 클릭해 추가합니다.

![i2cLCD1602 확장 클릭하여 추가](Tutorial_KR_images/ch20_p236_ext_step4.png)

4. 블록 메뉴에 **I2C_LCD1602** 카테고리가 생성되면 완료입니다.

![I2C_LCD1602 확장 추가 완료](Tutorial_KR_images/ch20_p236_ext_done.png)

#### 파이썬 코드 (Python code)

##### 필수 파이썬 라이브러리 파일을 micro:bit로 가져오기

본 튜토리얼의 파이썬 코드에서 LCD1602 모듈이나 DHT11 모듈을 사용하려면 먼저 라이브러리 파일(`I2C_LCD1602_Class.py`, `DHT11_RW.py`)을 micro:bit 내부 파일시스템에 복사(가져오기)해야 합니다.

1. C 드라이브에서 `mu_code` 폴더를 검색하여 엽니다(보통 `C:\Users\<사용자명>\mu_code`).

![C 드라이브에서 mu_code 검색](Tutorial_KR_images/ch20_p237_search_mucode.png)
![mu_code 폴더 더블 클릭](Tutorial_KR_images/ch20_p237_open_mucode.png)

2. 아래 경로에서 `I2C_LCD1602_Class.py`와 `DHT11_RW.py` 파일을 복사해 `mu_code` 폴더에 붙여넣습니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonLibrary` | `I2C_LCD1602_Class.py`, `DHT11_RW.py` |

붙여넣기가 완료되면 `mu_code` 폴더 안에 두 파일이 표시됩니다.

![mu_code 폴더에 복사된 라이브러리 파일](Tutorial_KR_images/ch20_p237_fig03.png)

3. Mu 에디터를 열고 상단의 **Files** 버튼을 클릭합니다. 오른쪽(`Files on your computer`) 목록에서 `I2C_LCD1602_Class.py`를 마우스 왼쪽 버튼으로 클릭한 채 왼쪽(`Files on your micro:bit`) 영역으로 드래그합니다.

![Mu Files에서 micro:bit로 라이브러리 드래그](Tutorial_KR_images/ch20_p238_mu_drag_lcd.png)

복사가 완료되면 왼쪽 목록에 `I2C_LCD1602_Class.py`가 나타납니다. (`DHT11_RW.py`가 필요한 경우에도 같은 방식으로 드래그합니다.)

![micro:bit로 복사 완료된 I2C_LCD1602_Class.py](Tutorial_KR_images/ch20_p238_fig02.png)
![DHT11_RW.py 복사 예시](Tutorial_KR_images/ch20_p238_mu_drag_dht.png)

> **주의:** micro:bit에 새 메인 프로그램을 Flash(다운로드)하면 내부 파일시스템에 복사해 둔 라이브러리 파일이 덮어씌워져 지워질 수 있습니다. 따라서 메인 코드를 Flash한 뒤(또는 새로 사용할 때마다) 필요 시 라이브러리 파일을 다시 micro:bit로 복사해 주세요.

##### 메인 파이썬 코드 실행

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/20.1_LCD1602` | `LCD1602.py` |

![Project 20.1 Mu 에디터 화면](Tutorial_KR_images/ch20_p239_fig01.png)

`I2C_LCD1602_Class.py` 파일을 micro:bit로 가져온 뒤 회로 연결을 확인하고 코드를 다운로드하면 LCD 화면에 현재 온도가 표시됩니다. 화면이 보이지 않거나 흐리면 뒷면 명암 조절 노브를 천천히 돌려 맞춰 주세요.

![LCD 뒷면 명암 조절 노브](Tutorial_KR_images/ch20_p239_fig02.png)

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *
from I2C_LCD1602_Class import *

lcd = I2C_LCD1602(0x27)

while True:
    lcd.puts("temperature:" + str(temperature()), 0, 0)
```

`I2C_LCD1602_Class` 모듈을 불러와 `lcd` 객체를 생성하고 I2C 주소를 지정합니다.
- 칩이 **PCF8574T**인 경우 I2C 주소: `0x27`
- 칩이 **PCF8574AT**인 경우 I2C 주소: `0x3F`

```python
from I2C_LCD1602_Class import *
lcd = I2C_LCD1602(0x27)
```

온도 데이터를 읽어 `I2C_LCD1602` 클래스의 `puts()` 메서드로 화면 `(0, 0)` 위치에 출력합니다.

```python
lcd.puts("temperature:" + str(temperature()), 0, 0)
```

##### 함수 참고 (Reference)

- **`puts(String, x, y)`**
  - `I2C_LCD1602` 클래스에 정의된 메서드로, LCD 화면의 `x`열(`0`~`15`), `y`행(`0`~`1`) 위치부터 문자열을 출력합니다.

---

## Chapter 21 모터 (Motor)

이 장에서는 **DC 모터**와 모터 드라이버 칩의 종합 응용을 배웁니다.

### Project 21.1 가변저항과 모터 (Potentiometer & Motor)

이 프로젝트에서는 회전형 가변저항으로 DC 모터의 회전 방향과 회전 속도를 제어합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M | x9 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 M/M | x3 | ![점퍼선 M/M](Tutorial_KR_images/shared_08_xref769.png) |
| 회전형 가변저항 (Rotary potentiometer) | x1 | ![가변저항](Tutorial_KR_images/shared_26_xref1362.png) |
| DC 모터 (Motor) | x1 | ![DC 모터](Tutorial_KR_images/ch21_p242_fig01.png) |
| L293D 모터 드라이버 IC | x1 | ![L293D](Tutorial_KR_images/ch21_p241_fig08.png) |

#### 부품 지식 (Component Knowledge)

##### L293D

**L293D**는 4채널 모터 드라이버 집적회로(IC) 칩입니다. 4개 포트로 단방향 DC 모터를 제어하거나, 2개 포트를 한 쌍으로 묶어 **양방향 DC 모터** 또는 스텝 모터를 구동할 수 있습니다.

![L293D 핀 배치도](Tutorial_KR_images/ch21_p242_fig02.png)

L293D 핀 기능 설명:

![L293D 핀 설명표](Tutorial_KR_images/ch21_p242_fig03.png)

*(자세한 내용은 L293D 데이터시트를 참고하세요.)*

L293D로 DC 모터를 구동하는 방법은 주로 두 가지입니다.

1. **단일 채널 연결 방식:** L293D의 1개 채널만 사용하여 PWM으로 모터 속도를 제어할 수 있지만, 모터가 **한 방향으로만 회전**합니다.

![L293D 단방향 1채널 연결](Tutorial_KR_images/ch21_p243_fig01.png)

2. **2채널(H-브리지) 연결 방식:** L293D의 2개 채널을 사용하여 한 채널에는 PWM 신호를 출력하고 다른 채널은 GND(로우 레벨)로 연결하면 모터 속도를 제어할 수 있습니다. 두 채널의 신호를 서로 맞바꾸면 모터의 **회전 속도뿐만 아니라 회전 방향까지 제어**할 수 있습니다.

![L293D 양방향 2채널 연결](Tutorial_KR_images/ch21_p243_fig02.png)

실제 응용에서는 보통 모터를 채널 1·2에 연결해 `In1`, `In2`에 서로 다른 레벨을 출력하여 회전 방향을 정하고 `Enable1` 핀에 PWM을 인가해 속도를 조절하거나(채널 3·4의 경우 `In3`, `In4`와 `Enable2` 사용), 한쪽 입력 핀을 LOW로 두고 반대쪽 입력 핀에 직접 PWM을 인가하여 방향과 속도를 동시에 제어합니다.

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 21.1 회로도](Tutorial_KR_images/ch21_p244_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 21.1 하드웨어 연결도](Tutorial_KR_images/ch21_p244_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/21.1_Motor` | `Motor.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 21.1 MakeCode 전체 화면](Tutorial_KR_images/ch21_p245_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드한 뒤 가변저항을 돌려 보세요.
- 가변저항이 **가운데 위치**에 있을 때: 모터가 **정지**합니다.
- 가변저항이 가운데에서 멀어질수록: 모터의 **회전 속도가 빨라지며**, 끝까지 돌리면 최대 속도에 도달합니다.
- 가변저항을 가운데 기준으로 왼쪽으로 돌릴 때와 오른쪽으로 돌릴 때 모터의 **회전 방향이 반대로** 바뀝니다.

가변저항이 연결된 `P0` 핀의 아날로그 값을 읽습니다. 값이 `411` 이하이면 정방향 회전, `612` 이상이면 역방향 회전, `411`~`612` 사이(중앙 데드존)이면 모터를 정지시킵니다.

![가변저항 값 구간별 모터 제어 조건 블록](Tutorial_KR_images/ch21_p246_fig01.png)

`P2`를 로우 레벨(`0`)로 설정하고 `P1`에서 주기 20ms의 PWM 신호를 가변저항 값에 비례하는 듀티 사이클로 출력하여 모터를 정방향으로 회전시킵니다.

![모터 정방향 PWM 출력 블록](Tutorial_KR_images/ch21_p246_fig02.png)

`P1`을 로우 레벨(`0`)로 설정하고 `P2`에서 주기 20ms의 PWM 신호를 가변저항 값에 비례하는 듀티 사이클로 출력하여 모터를 역방향으로 회전시킵니다.

![모터 역방향 PWM 출력 블록](Tutorial_KR_images/ch21_p246_fig03.png)

`P1`과 `P2` 핀에 모두 하이 레벨(`1`)을 출력하면 모터 양단의 전위차가 0이 되어 회전이 멈춥니다.

![모터 정지 블록](Tutorial_KR_images/ch21_p246_fig04.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![analog write pin 블록](Tutorial_KR_images/ch21_p247_fig01.png) | 지정한 핀에 아날로그(PWM) 신호(`0`~`1023`)를 출력합니다. |
| ![analog set period 블록](Tutorial_KR_images/ch21_p247_fig02.png) | 지정한 아날로그 핀의 PWM 신호 주기(마이크로초, μs)를 설정합니다. 이 블록을 호출하기 전에 해당 핀에 아날로그 출력을 설정해야 합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/21.1_Motor` | `Motor.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 21.1 Mu 에디터 화면](Tutorial_KR_images/ch21_p248_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드한 뒤 가변저항을 돌리면, 가운데 위치에서는 정지하고 좌우로 돌릴수록 각 방향으로 모터 회전 속도가 빨라집니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    potentiometer = pin0.read_analog()
    if potentiometer <= 411:
        pin2.write_digital(0)
        pin1.write_analog((411 - potentiometer) / 411 * 1023)
        pin1.set_analog_period(20)
    elif potentiometer >= 612:
        pin1.write_digital(0)
        pin2.write_analog((potentiometer - 612) / 411 * 1023)
        pin2.set_analog_period(20)
    else:
        pin1.write_digital(1)
        pin2.write_digital(1)
```

`P0`에서 가변저항 값을 읽어 구간에 따라 정방향(`<= 411`), 역방향(`>= 612`), 정지(`411 < 값 < 612`)를 결정하고, 각 회전 방향에 맞춰 20ms 주기의 PWM 신호를 출력합니다.

##### 함수 참고 (Reference)

- **`pin.set_analog_period(int)`**
  - 해당 핀의 PWM 출력 주기를 밀리초(ms) 단위로 설정합니다.
  - 참고: https://en.wikipedia.org/wiki/Pulse-width_modulation
- **`pin.write_analog(value)`**
  - `0`~`1023` 사이의 값으로 PWM 신호를 출력합니다.

---

## Chapter 22 서보 모터 (Servo)

이 장에서는 지정한 각도로 정밀하게 회전시킬 수 있는 회전형 액추에이터인 **서보 모터(Servo)**에 대해 배웁니다.

### Project 22.1 스윕 동작 (Sweep)

이 프로젝트에서는 서보 모터를 0°에서 180°까지, 다시 180°에서 0°까지 왕복 회전시킵니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 서보 모터 (Servo) | x1 | ![서보 모터](Tutorial_KR_images/shared_41_xref1898.png) |
| 점퍼선 F/M | x3 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |

#### 부품 지식 (Component Knowledge)

##### 서보 모터 (Servo)

서보 모터는 DC 모터, 토크를 높여주는 감속 기어 세트, 위치 센서, 그리고 제어 회로 기판이 하나로 통합된 소형 모듈입니다. 대부분의 서보 모터는 혼(Horn)이 **0° ~ 180°** 범위로 회전합니다. 일반 DC 모터보다 훨씬 높은 토크를 낼 수 있어 모형 자동차, RC 비행기, 로봇 관절 제어 등에 널리 사용됩니다.

서보 모터에는 3핀 커넥터로 연결된 3개의 전선이 있습니다:
- **신호선 (1-Signal):** 주황색 선
- **전원 양극 (2-VCC):** 빨간색 선
- **전원 음극 (3-GND):** 갈색 선

![서보 모터 실물 및 3선 배선 색상](Tutorial_KR_images/ch22_p251_fig01.png)

서보 모터를 구동하려면 **50Hz(주기 20ms) PWM 신호**를 사용합니다. 한 주기(20ms) 내에서 하이 레벨이 유지되는 시간(펄스 폭) **0.5ms ~ 2.5ms**가 서보 각도 **0° ~ 180°**에 선형적으로 대응합니다.

| 하이 레벨 지속 시간 (펄스 폭) | 서보 회전 각도 |
| :---: | :---: |
| `0.5ms` | `0°` |
| `1.0ms` | `45°` |
| `1.5ms` | `90°` |
| `2.0ms` | `135°` |
| `2.5ms` | `180°` |

주기 20ms 기준에서 펄스 폭 0.5ms ~ 2.5ms는 듀티 사이클 2.5% ~ 12.5%에 해당하므로, micro:bit의 `write_analog()` 값(`0`~`1023`)으로는 **`25.6` ~ `128`** 범위에 해당합니다.

#### 회로 연결 (Circuit)

이 회로에서 서보 모터는 **5V 전원**을 공급받으며, micro:bit의 `P0` 핀이 서보 회전 각도를 제어합니다.

##### 회로도 (Schematic diagram)

![Project 22.1 회로도](Tutorial_KR_images/ch22_p252_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 22.1 하드웨어 연결도](Tutorial_KR_images/ch22_p252_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/22.1_Sweep` | `Sweep.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 22.1 MakeCode 전체 화면](Tutorial_KR_images/ch22_p253_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드하면, 서보 모터가 0°에서 180°로 회전했다가 다시 180°에서 0°로 돌아오는 왕복 동작을 무한 반복합니다.

`0`~`180` 반복문에서 서보를 0°에서 180°로 서서히 회전시킵니다.

![0°에서 180° 회전 반복 블록](Tutorial_KR_images/ch22_p253_fig02.png)

다음 `0`~`180` 반복문에서는 `180 - index2` 값을 사용해 서보를 180°에서 0°로 되돌립니다.

![180°에서 0° 회전 반복 블록](Tutorial_KR_images/ch22_p254_fig01.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![servo write pin 블록](Tutorial_KR_images/ch22_p254_fig02.png) | 지정한 핀에 연결된 서보 모터에 목표 각도 값을 출력하여 축을 회전시킵니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/22.1_Sweep` | `Sweep.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 22.1 Mu 에디터 화면](Tutorial_KR_images/ch22_p255_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드하면 서보 모터가 0°~180° 사이를 왕복 회전합니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

def map(value, fromLow, fromHigh, toLow, toHigh):
    return (toHigh - toLow) * (value - fromLow) / (fromHigh - fromLow) + toLow

while True:
    pin0.set_analog_period(20)
    for i in range(180):
        pin0.write_analog(map(i, 0, 180, 25.6, 128))
        sleep(5)
    for i in range(180, 0, -1):
        pin0.write_analog(map(i, 0, 180, 25.6, 128))
        sleep(5)
```

PWM 주기를 20ms(50Hz)로 설정한 뒤, `map()` 함수로 `0`~`180` 각도를 아날로그 값 `25.6`~`128`로 변환하여 0°→180° 및 180°→0°로 부드럽게 왕복 회전시킵니다.

---

### Project 22.2 노브 제어 (Knob)

이 프로젝트에서는 회전형 가변저항(노브)을 돌려 서보 모터의 회전 각도를 실시간으로 제어합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 서보 모터 (Servo) | x1 | ![서보 모터](Tutorial_KR_images/shared_41_xref1898.png) |
| 회전형 가변저항 (Rotary potentiometer) | x1 | ![가변저항](Tutorial_KR_images/shared_26_xref1362.png) |
| 점퍼선 F/M | x6 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |

#### 회로 연결 (Circuit)

이 회로에서 micro:bit의 `P0` 핀은 가변저항의 전압을 읽고, `P1` 핀은 서보 모터를 구동합니다.

##### 회로도 (Schematic diagram)

![Project 22.2 회로도](Tutorial_KR_images/ch22_p258_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 22.2 하드웨어 연결도](Tutorial_KR_images/ch22_p258_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/22.2_Knob` | `Knob.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 22.2 MakeCode 전체 화면](Tutorial_KR_images/ch22_p259_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드한 뒤 가변저항을 돌리면, 서보 모터가 가변저항의 회전을 따라 함께 회전합니다.

![가변저항 회전 시 서보 연동 동작](Tutorial_KR_images/ch22_p259_knob_demo.png)

`P0` 핀의 아날로그 값(`0`~`1023`)을 읽어 서보 각도 범위(`0`~`180`)로 매핑한 뒤 `P1` 핀으로 서보를 구동합니다.

![가변저항 값 매핑 및 서보 각도 출력 블록](Tutorial_KR_images/ch22_p259_fig04.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/22.2_Knob` | `Knob.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 22.2 Mu 에디터 화면](Tutorial_KR_images/ch22_p260_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드한 뒤 가변저항을 돌리면 서보 모터가 따라 회전합니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

def map(value, fromLow, fromHigh, toLow, toHigh):
    return (toHigh - toLow) * (value - fromLow) / (fromHigh - fromLow) + toLow

while True:
    value = pin0.read_analog()
    pin1.set_analog_period(20)
    pin1.write_analog(map(value, 0, 1023, 25.6, 128))
```

`P0` 핀의 아날로그 값(`0`~`1023`)을 읽어 `map()` 함수로 `25.6`~`128` 범위로 변환하고, 주기 20ms의 PWM 신호를 `P1` 핀에 출력해 서보 각도를 실시간 제어합니다.

---

## Chapter 23 초음파 거리 측정 (Ultrasonic Ranging)

이 장에서는 초음파를 이용해 거리를 측정하는 모듈인 **HC-SR04**에 대해 배웁니다.

### Project 23.1 초음파 거리 측정 (Ultrasonic Ranging)

이 프로젝트에서는 HC-SR04 초음파 센서 모듈로 전방 장애물까지의 거리를 측정하여 I2C LCD1602 화면에 표시합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| I2C LCD1602 모듈 | x1 | ![I2C LCD1602](Tutorial_KR_images/shared_37_xref1780.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/F | x8 | ![점퍼선 F/F](Tutorial_KR_images/ch03_p051_fig03.png) |
| HC-SR04 초음파 센서 | x1 | ![HC-SR04](Tutorial_KR_images/shared_42_xref1955.png) |

#### 부품 지식 (Component Knowledge)

##### HC-SR04 초음파 거리 측정 모듈

초음파 거리 측정 모듈은 초음파가 장애물을 만나면 반사되어 돌아오는 원리를 이용합니다. 초음파를 발사한 시점부터 장애물에 부딪혀 반사되어 돌아온 초음파를 수신한 시점까지의 시간 간격($t$)을 측정합니다. 공기 중 음속은 약 $v = 340\text{m/s}$로 일정하므로, 초음파 모듈과 장애물 사이의 편도 거리 $s$는 다음과 같이 계산할 수 있습니다:

$$s = \frac{v \cdot t}{2}$$

![초음파 반사 거리 측정 원리](Tutorial_KR_images/ch23_p262_fig01.png)

HC-SR04 모듈은 초음파 **송신부(Transmitter)**와 **수신부(Receiver)**를 모두 내장하고 있습니다. 송신부는 전기 신호를 사람의 가청 주파수를 넘는 고주파 음파로 변환해 방출하며, 수신부는 반사된 음파를 다시 전기 신호로 변환합니다.

![HC-SR04 실물](Tutorial_KR_images/shared_42_xref1955.png) ![HC-SR04 기호 및 핀](Tutorial_KR_images/ch23_p262_fig03.png)

##### 핀 설명 (Pin description)

| 핀 이름 | 설명 |
| :--- | :--- |
| `VCC` | 전원 공급 핀 (+5V) |
| `Trig` | 트리거 입력 핀 (초음파 발사 신호) |
| `Echo` | 에코 출력 핀 (초음파 왕복 시간 펄스 출력) |
| `GND` | 접지 (GND) |

##### 기술 사양 (Technical specs)

- 동작 전압: `5V` / 동작 전류: `12mA`
- 측정 가능 거리: 최소 `2cm` ~ 최대 `200cm`

##### 동작 방식 (Instructions for Use)

`Trig` 핀에 최소 **10μs 이상**의 하이 레벨 펄스를 출력하면 모듈이 초음파 발사를 시작하고, 동시에 `Echo` 핀이 하이 레벨로 올라갑니다. 장애물에 반사된 초음파가 수신되면 `Echo` 핀이 로우 레벨로 떨어집니다. 따라서 **`Echo` 핀이 하이 레벨을 유지한 시간**이 초음파가 발사되어 돌아오기까지의 총 왕복 시간($t$)이며, $s = vt / 2$ 공식으로 거리를 구합니다.

![HC-SR04 Trig/Echo 타이밍 다이어그램](Tutorial_KR_images/ch23_p263_fig01.png)

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 23.1 회로도](Tutorial_KR_images/ch23_p264_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 23.1 하드웨어 연결도](Tutorial_KR_images/ch23_p264_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/23.1_UltrasonicRanging` | `UltrasonicRanging.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 23.1 MakeCode 전체 화면](Tutorial_KR_images/ch23_p265_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드하면 LCD 화면에 초음파 센서와 장애물 사이의 거리가 **cm 단위**로 표시됩니다.

먼저 LCD를 초기화합니다.

![LCD 초기화 블록](Tutorial_KR_images/ch23_p266_fig01.png)

초음파 모듈로 측정한 장애물 거리를 변수 `distance`에 저장한 뒤 1초마다 LCD 화면을 새로고침하여 표시합니다.

![초음파 거리 측정 및 LCD 출력 블록](Tutorial_KR_images/ch23_p266_fig02.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![sonar ping 블록](Tutorial_KR_images/ch23_p266_fig03.png) | 초음파 센서(Trig, Echo 핀 및 단위 지정)로 감지한 장애물까지의 거리를 반환합니다. |

##### 초음파(Sonar) 확장 기능 추가 방법 (Extensions)

새 MakeCode 프로젝트에 초음파 확장 블록을 추가하려면 다음 순서를 따르세요.

1. 블록 메뉴 하단의 **Advanced(고급)** → **Extensions(확장)**를 클릭합니다.

![MakeCode Advanced 및 Extensions 클릭](Tutorial_KR_images/ch23_p267_ext_step12.png)

2. 검색창에 `sensors`를 입력해 검색합니다.

![sensors 확장 검색](Tutorial_KR_images/ch23_p267_ext_step3.png)

3. 검색 결과에서 **sonar** 카드를 클릭해 추가합니다.

![sonar 확장 클릭하여 추가](Tutorial_KR_images/ch23_p268_ext_step4.png)

4. 블록 메뉴에 **Sonar** 카테고리가 추가되면 완료입니다.

![Sonar 확장 추가 완료](Tutorial_KR_images/ch23_p268_ext_done.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/23.1_UltrasonicRanging` | `UltrasonicRanging.py` |

> **주의:** 코드를 다운로드하기 전에 Chapter 20에서 설명한 방법으로 `I2C_LCD1602_Class.py` 파일을 micro:bit로 먼저 가져와야 합니다.

![Project 23.1 Mu 에디터 화면](Tutorial_KR_images/ch23_p269_fig01.png)

`I2C_LCD1602_Class.py` 파일을 가져온 뒤 회로 연결을 확인하고 코드를 micro:bit에 다운로드하면, LCD 화면에 장애물까지의 거리가 cm 단위로 표시됩니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *
from I2C_LCD1602_Class import *
from time import sleep_us, ticks_us

def getdistance():
    distance = 0
    pin1.write_digital(1)
    sleep_us(15)
    pin1.write_digital(0)
    while pin0.read_digital() == 0:
        pass
    if pin0.read_digital() == 1:
        ts = ticks_us()
        while pin0.read_digital() == 1:
            pass
        te = ticks_us()
        tc = te - ts
        print(te, ts)
        distance = (tc * 170) * 0.0001
    return distance

lcd = I2C_LCD1602(0x27)

while True:
    distance = round(getdistance())
    lcd.clear()
    lcd.puts("Distance is:", 0, 0)
    lcd.puts(str(distance), 12, 0)
    sleep(1000)
```

사용자 정의 `getdistance()` 함수는 `pin1`(Trig)에 15μs 하이 펄스를 보낸 뒤 `pin0`(Echo)이 하이 레벨을 유지한 시간(`tc = te - ts`, 단위 μs)을 측정하고, 음속 $340\text{m/s}$의 절반($170\text{m/s} = 0.017\text{cm/}\mu\text{s}$)을 곱해 cm 단위의 거리를 반환합니다.

이후 `I2C_LCD1602(0x27)` 객체를 생성하고 1초마다 `getdistance()` 값을 반올림해 LCD에 표시합니다.

##### 함수 참고 (Reference)

- **`getdistance()`**
  - 초음파 모듈로부터 전방 장애물까지의 거리를 cm 단위로 반환하는 사용자 정의 함수입니다.

---

## 마치며 (What's Next?)

이 학습 여정에 함께해 주셔서 감사합니다!

이로써 본 튜토리얼의 모든 과정을 마쳤습니다. 튜토리얼 내용이나 키트 구성품과 관련해 오류, 누락, 제안 사항 또는 문의 사항이 있으시면 언제든 아래 이메일로 연락해 주세요:

- 고객 지원: `support@freenove.com`

micro:bit로 더 심화된 프로젝트를 만들어 보고 싶다면 스마트 자동차 키트인 **Micro:bit Rover**도 Freenove 웹사이트에서 확인해 보실 수 있습니다:
- http://www.freenove.com/store.html

Arduino, Raspberry Pi, 스마트 카, 로보틱스 등 다양한 과학·기술 제품에 관심이 있으시다면 Freenove 공식 웹사이트를 방문해 주세요:
- http://www.freenove.com/

Freenove 제품을 선택해 주셔서 다시 한 번 감사드립니다.
