# micro:bit 튜토리얼 한글판 (Chapter 11 ~ Chapter 16)

> 원문: `Tutorial.pdf` (Freenove Ultimate Starter Kit for micro:bit, p.128 ~ p.198 / 인쇄 페이지 122 ~ 192)

---

## 목차

- [Chapter 11 지자기 센서 (Magnetometer)](#chapter-11-지자기-센서-magnetometer)
  - [Project 11.1 지자기 센서 데이터 표시하기 (Display Magnetometer Data)](#project-111-지자기-센서-데이터-표시하기-display-magnetometer-data)
  - [Project 11.2 전자 나침반 (Electronic Compass)](#project-112-전자-나침반-electronic-compass)
- [Chapter 12 가속도 센서 (Accelerometer)](#chapter-12-가속도-센서-accelerometer)
  - [Project 12.1 가속도 센서 데이터 표시하기 (Display Accelerometer Data)](#project-121-가속도-센서-데이터-표시하기-display-accelerometer-data)
  - [Project 12.2 수평계 (Gradiometer)](#project-122-수평계-gradiometer)
- [Chapter 13 가변저항 (Potentiometer)](#chapter-13-가변저항-potentiometer)
  - [Project 13.1 가변저항 (Potentiometer)](#project-131-가변저항-potentiometer)
- [Chapter 14 가변저항과 LED (Potentiometer and LED)](#chapter-14-가변저항과-led-potentiometer-and-led)
  - [Project 14.1 은은한 조명 (Soft Light)](#project-141-은은한-조명-soft-light)
  - [Project 14.2 다채로운 은은한 조명 (Multicolored Soft Light)](#project-142-다채로운-은은한-조명-multicolored-soft-light)
  - [Project 14.3 무지개 조명 (Rainbow Light)](#project-143-무지개-조명-rainbow-light)
- [Chapter 15 조도 센서 (Light Sensor)](#chapter-15-조도-센서-light-sensor)
  - [Project 15.1 내장 조도 센서 (Built-in Light Sensor)](#project-151-내장-조도-센서-built-in-light-sensor)
  - [Project 15.2 야간 조명 (Night Light)](#project-152-야간-조명-night-light)
- [Chapter 16 온도 센서 (Temperature Sensor)](#chapter-16-온도-센서-temperature-sensor)
  - [Project 16.1 내장 온도 센서 (Built-in Temperature Sensor)](#project-161-내장-온도-센서-built-in-temperature-sensor)
  - [Project 16.2 서미스터 (Thermistor)](#project-162-서미스터-thermistor)

---

## Chapter 11 지자기 센서 (Magnetometer)

이 장에서는 micro:bit에 내장된 **지자기 센서(Magnetometer, 나침반 칩)**에 대해 배웁니다.

### Project 11.1 지자기 센서 데이터 표시하기 (Display Magnetometer Data)

이 프로젝트에서는 지자기 센서에서 읽어온 방위각 데이터를 시리얼 콘솔에 출력합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |

#### 회로 연결 (Circuit)

micro USB 케이블로 micro:bit와 PC를 연결합니다.

##### 하드웨어 연결도 (Hardware connection)

![Project 11.1 USB 연결도](Tutorial_KR_images/ch10_p123_usb_connect.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/11.1_DisplayMagnetometerData` | `DisplayMagnetometerData.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 11.1 MakeCode 전체 화면](Tutorial_KR_images/ch11_p129_fig01.png)

연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드합니다. 다운로드가 완료되면 지자기 센서를 **보정(Calibration)**해야 합니다(지자기 센서를 사용하는 프로그램은 처음 실행 시 반드시 보정 과정이 필요합니다). 지자기 센서 보정이 시작되면 보정이 완료될 때까지 프로그램이 일시 정지합니다. LED 매트릭스에 안내 메시지가 스크롤되면, 화면의 **모든 LED가 켜질 때까지** micro:bit를 이리저리 기울이고 회전시킵니다. 모든 LED가 채워진 뒤 웃는 얼굴(스마일) 아이콘이 표시되면 보정이 완료된 것입니다.

![지자기 센서 보정 과정](Tutorial_KR_images/shared_22_xref1205.png) ![지자기 센서 보정 완료(스마일)](Tutorial_KR_images/shared_23_xref1206.png)

보정이 끝나면 시리얼 콘솔을 열고 micro:bit를 책상 위에 수평으로 놓은 상태에서 시계 방향 또는 반시계 방향으로 회전시켜 보세요. 지자기 센서에서 읽어온 방위각(각도 오프셋)이 다음과 같이 표시됩니다.

![지자기 센서 시리얼 콘솔 그래프](Tutorial_KR_images/ch11_p130_fig01.png)
![지자기 센서 시리얼 콘솔 텍스트](Tutorial_KR_images/ch11_p130_fig02.png)

*(출력 앞의 숫자 `3` 등은 동일한 값이 연속으로 읽힌 횟수를 의미합니다.)*

이 방위각(각도 오프셋)은 아래 그림과 같이 micro:bit가 향하는 방향과 **지리적 북극(정북)** 사이의 각도를 나타냅니다.

![micro:bit 방향과 정북(North) 사이의 방위각](Tutorial_KR_images/shared_24_xref1213.png)

지자기 센서에서 읽어온 방위각을 변수 `azimuth`에 저장합니다.

![방위각 저장 블록](Tutorial_KR_images/ch11_p131_fig01.png)

그런 다음 변수 `azimuth`의 값을 시리얼 포트로 출력합니다.

![방위각 시리얼 출력 블록](Tutorial_KR_images/ch11_p131_fig02.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![serial write line 블록](Tutorial_KR_images/ch11_p131_fig03.png) | 시리얼 포트로 문자열을 출력하고 끝에 줄바꿈 문자(`\r\n`)를 추가해 새 줄로 넘깁니다. |
| ![serial write number 블록](Tutorial_KR_images/ch11_p131_fig04.png) | 시리얼 포트로 숫자를 출력합니다. |
| ![compass heading 블록](Tutorial_KR_images/ch11_p131_fig05.png) | micro:bit의 지자기 센서로 나침반 방위각(`0` ~ `359`도)을 측정합니다. 각 숫자에 따라 북(0°), 동(90°), 남(180°), 서(270°) 방향을 나타냅니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/11.1_DisplayMagnetometerData` | `DisplayMagnetometerData.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 11.1 Mu 에디터 화면](Tutorial_KR_images/ch11_p132_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드합니다. 다운로드 후 아래 그림처럼 Mu 에디터 상단의 **REPL** 버튼을 클릭합니다.

![Mu 에디터 REPL 버튼 클릭](Tutorial_KR_images/ch11_p132_mu_repl.png)

micro:bit의 리셋 버튼을 누르면 지자기 센서 보정이 시작됩니다. LED 화면에 안내 문구가 흐르면 **모든 LED가 켜질 때까지** micro:bit를 회전시켜 보정을 완료합니다. 웃는 얼굴(스마일)이 표시되면 보정이 끝납니다.

![지자기 센서 보정 과정](Tutorial_KR_images/shared_22_xref1205.png) ![지자기 센서 보정 완료](Tutorial_KR_images/shared_23_xref1206.png)

micro:bit를 책상 위에 수평으로 놓고 시계 방향 또는 반시계 방향으로 돌리면 지자기 센서에서 읽어온 방위각이 다음과 같이 REPL 창에 출력됩니다.

![Mu 에디터 REPL 방위각 출력 1](Tutorial_KR_images/ch11_p133_fig03.png)
![Mu 에디터 REPL 방위각 출력 2](Tutorial_KR_images/ch11_p133_fig04.png)

출력되는 방위각은 아래 그림과 같이 micro:bit의 방향과 지리적 북극 사이의 각도입니다.

![micro:bit 방향과 정북 사이의 각도](Tutorial_KR_images/shared_24_xref1213.png)

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

compass.calibrate()

while True:
    azimuth = compass.heading()
    uart.write(str(azimuth) + "\r\n")
    sleep(1000)
```

먼저 지자기 센서를 보정합니다.

```python
compass.calibrate()
```

지자기 센서에서 읽어온 방위각을 `azimuth` 변수에 저장한 뒤, 1초마다 시리얼 포트로 출력합니다.

```python
azimuth = compass.heading()
uart.write(str(azimuth) + "\r\n")
sleep(1000)
```

##### 함수 참고 (Reference)

- **`compass.calibrate()`**
  - 보정 과정을 시작합니다. LED 매트릭스에 안내 메시지가 스크롤되며, 모든 LED가 켜질 때까지 micro:bit를 회전시켜야 합니다.
- **`compass.heading()`**
  - 측정된 자기장 값으로부터 계산된 나침반 방위각을 `0`~`360` 범위의 정수로 반환합니다. 정북이 `0°`이며 시계 방향으로 각도가 증가합니다.

---

### Project 11.2 전자 나침반 (Electronic Compass)

이 프로젝트에서는 micro:bit로 **전자 나침반**을 만들어, micro:bit를 어느 방향으로 돌려도 LED 화면의 화살표가 항상 지리적 북극(정북)을 가리키도록 합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |

#### 회로 연결 (Circuit)

micro USB 케이블로 micro:bit와 PC를 연결합니다.

##### 하드웨어 연결도 (Hardware connection)

![Project 11.2 USB 연결도](Tutorial_KR_images/ch10_p123_usb_connect.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/11.2_ElectronicCompass` | `ElectronicCompass.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 11.2 MakeCode 전체 화면](Tutorial_KR_images/ch11_p136_fig01.png)

연결을 확인하고 코드를 micro:bit에 다운로드한 뒤 전자 나침반을 보정합니다. 보정이 끝나면 micro:bit를 수평으로 두고 회전시켜 보세요. 화면의 화살표가 항상 지리적 북극(정북)을 가리킵니다.

화살표는 북서(NW), 서(W), 남서(SW), 남(S), 남동(SE), 동(E), 북동(NE), 북(N)의 8방향을 가리키며, 각 방향은 **45°** 간격입니다. 예를 들어 micro:bit가 정북에서 시계 방향으로 45° 회전하여 북동쪽을 향하게 되면, 화면에 표시되는 화살표는 반대로 `-45°` 회전하여 micro:bit 기준으로 북서쪽(즉, 실제 지리적 북극 방향)을 가리켜야 합니다. 따라서 정북으로부터의 방위각 오프셋(`azimuth`)에 따라 화살표 방향을 조절합니다.

- `azimuth`가 `22.5` 미만 또는 `337.5` 초과일 때: 화살표는 micro:bit의 **정북(North)**을 가리킴
- `azimuth`가 `22.5` 초과 `67.5` 미만일 때: 화살표는 micro:bit의 **북서(NorthWest)**를 가리킴
- 이와 동일한 방식으로 45° 간격마다 해당 방향의 화살표를 표시하여 항상 지리적 정북을 가리키게 합니다(아래 그림 참조).

![방위각에 따른 8방향 전자 나침반 화살표 매핑](Tutorial_KR_images/shared_25_xref1256.png)

지자기 센서에서 읽어온 방위각을 변수 `azimuth`에 저장합니다.

![방위각 변수 저장 블록](Tutorial_KR_images/ch11_p138_fig01.png)

변수 `azimuth`의 값 범위를 판별하여 화살표 방향을 변경합니다.

![방위각 조건 분기 및 화살표 표시 블록](Tutorial_KR_images/ch11_p138_fig02.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![if-else 조건 블록](Tutorial_KR_images/ch11_p138_fig03.png) | 불리언(Boolean) 조건이 참(true)인지 거짓(false)인지에 따라 해당 코드를 실행합니다. |
| ![show arrow 블록](Tutorial_KR_images/ch11_p138_fig04.png) | 선택한 방향의 화살표를 LED 화면에 표시합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/11.2_ElectronicCompass` | `ElectronicCompass.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 11.2 Mu 에디터 화면](Tutorial_KR_images/ch11_p139_fig01.png)

연결을 확인하고 코드를 micro:bit에 다운로드한 뒤 전자 나침반을 보정합니다. 보정 후 micro:bit를 수평으로 두고 회전시키면 화살표가 항상 지리적 북극을 가리킵니다.

원리는 블록 코드와 동일하게 45° 간격의 8방향 화살표를 사용하여 항상 정북을 가리키도록 제어합니다.

![방위각에 따른 8방향 화살표 매핑](Tutorial_KR_images/shared_25_xref1256.png)

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

compass.calibrate()

while True:
    azimuth = compass.heading()
    if azimuth < 22.5 and azimuth < 67.5:
        display.show(Image.ARROW_NW)
    elif azimuth < 67.5 and azimuth < 112.5:
        display.show(Image.ARROW_W)
    elif azimuth < 112.5 and azimuth < 157.5:
        display.show(Image.ARROW_SW)
    elif azimuth < 157.5 and azimuth < 202.5:
        display.show(Image.ARROW_S)
    elif azimuth < 202.5 and azimuth < 247.5:
        display.show(Image.ARROW_SE)
    elif azimuth < 247.5 and azimuth < 292.5:
        display.show(Image.ARROW_E)
    elif azimuth < 292.5 and azimuth < 337.5:
        display.show(Image.ARROW_NE)
    elif azimuth < 22.5 or azimuth > 337.5:
        display.show(Image.ARROW_N)
```

> **참고 (원본 예제 코드 주의사항):** 원본 프로젝트 파일(`ElectronicCompass.py`)과 PDF에는 첫 부등호가 `<`로 잘못 입력되어 있습니다(예: `azimuth < 22.5 and azimuth < 67.5`). 정확한 각도 구간 판별을 위해서는 `if azimuth > 22.5 and azimuth < 67.5:`, `elif azimuth >= 67.5 and azimuth < 112.5:` 형태로 첫 비교 연산자를 `>`(또는 `>=`)로 수정해 사용하시기 바랍니다.

먼저 전자 나침반을 보정하고 방위각 데이터를 `azimuth` 변수에 저장합니다.

```python
compass.calibrate()
azimuth = compass.heading()
```

이후 `azimuth` 값에 따라 8방향 화살표 이미지를 LED 화면에 출력합니다.

---

## Chapter 12 가속도 센서 (Accelerometer)

이 장에서는 micro:bit에 내장된 **가속도 센서(Accelerometer)**에 대해 배웁니다.

### Project 12.1 가속도 센서 데이터 표시하기 (Display Accelerometer Data)

이 프로젝트에서는 가속도 센서에서 X, Y, Z축 데이터를 읽어 시리얼 콘솔에 출력합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |

#### 회로 연결 (Circuit)

micro USB 케이블로 micro:bit와 PC를 연결합니다.

##### 하드웨어 연결도 (Hardware connection)

![Project 12.1 USB 연결도](Tutorial_KR_images/ch10_p123_usb_connect.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/12.1_DisplayAccelerometerData` | `DisplayAccelerometerData.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 12.1 MakeCode 전체 화면](Tutorial_KR_images/ch12_p143_fig01.png)

연결을 확인하고 코드를 micro:bit에 다운로드한 뒤 시리얼 콘솔을 열면 아래와 같이 가속도 센서 데이터를 실시간으로 볼 수 있습니다.

![가속도 센서 시리얼 콘솔 그래프](Tutorial_KR_images/ch12_p144_fig01.png)
![가속도 센서 시리얼 콘솔 텍스트](Tutorial_KR_images/ch12_p144_fig02.png)

3개 축 방향(X, Y, Z)의 가속도 값을 읽어 1초마다 시리얼 포트로 출력합니다.

![3축 가속도 읽기 및 시리얼 출력 블록](Tutorial_KR_images/ch12_p144_fig03.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![acceleration 블록](Tutorial_KR_images/ch12_p145_fig01.png) | 3차원 축(x, y, z) 중 한 방향의 가속도 값 또는 전체 합성 가속도(strength) 값을 mg 단위로 가져옵니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/12.1_DisplayAccelerometerData` | `DisplayAccelerometerData.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 12.1 Mu 에디터 화면](Tutorial_KR_images/ch12_p145_fig02.png)

연결을 확인하고 코드를 micro:bit에 다운로드합니다. 다운로드 후 Mu 에디터에서 **REPL**과 **Plotter(플로터)**를 클릭하면 가속도 센서가 수집한 X축, Y축, Z축 데이터를 숫자와 그래프로 동시에 볼 수 있습니다.

![Mu 에디터 REPL 및 Plotter 가속도 출력](Tutorial_KR_images/ch12_p145_mu_plotter_repl.png)

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    uart.write(str(accelerometer.get_values()) + "\r\n")
    sleep(1000)
```

1초마다 가속도 데이터를 읽어 시리얼 포트로 출력합니다.

```python
uart.write(str(accelerometer.get_values()) + "\r\n")
sleep(1000)
```

##### 함수 참고 (Reference)

- **`accelerometer.get_values()`**
  - 모든 축의 가속도 측정값을 `(X, Y, Z)` 순서의 3개 정수 튜플로 한 번에 가져옵니다. 기본 측정 범위는 `±2g`이므로 X, Y, Z 값은 `±2000mg` 범위 내에 있습니다.

---

### Project 12.2 수평계 (Gradiometer)

이 프로젝트에서는 가속도 센서를 활용하여 micro:bit의 기울기를 LED 점의 위치로 보여주는 **수평계(기울기계, Gradiometer)**를 만듭니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |

#### 회로 연결 (Circuit)

micro USB 케이블로 micro:bit와 PC를 연결합니다.

##### 하드웨어 연결도 (Hardware connection)

![Project 12.2 USB 연결도](Tutorial_KR_images/ch10_p123_usb_connect.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/12.2_Gradienter` | `Gradienter.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 12.2 MakeCode 전체 화면](Tutorial_KR_images/ch12_p148_fig01.png)

연결을 확인하고 코드를 micro:bit에 다운로드하면, micro:bit를 기울일 때마다 LED 도트 매트릭스의 불빛 위치가 기울기에 따라 움직이는 것을 관찰할 수 있습니다.

micro:bit의 X축(roll)과 Y축(pitch) 회전 기울기 각도를 감지합니다. 반환값 범위는 `-180°` ~ `180°`이지만, 이 프로젝트에서는 그렇게 넓은 각도 범위가 필요하지 않으므로 `constrain` 블록으로 `-30°` ~ `30°` 범위로 제한합니다.

![기울기 각도 감지 및 범위 제한 블록](Tutorial_KR_images/ch12_p148_fig02.png)

LED 화면이 `5×5` 크기이므로 `-30` ~ `30` 범위를 `0` ~ `4` 범위로 매핑(반올림 포함)하여 변수 `X`, `Y`에 할당합니다.

![기울기를 0~4 좌표로 매핑하는 블록](Tutorial_KR_images/ch12_p148_fig03.png)

먼저 화면의 모든 LED를 끈 다음, 변수 `X`, `Y` 좌표에 해당하는 LED만 켭니다.

![화면 지우기 및 X, Y 좌표 LED 켜기 블록](Tutorial_KR_images/ch12_p149_fig01.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![rotation pitch 블록](Tutorial_KR_images/ch12_p149_fig02.png) | micro:bit가 각 방향(pitch/roll)으로 얼마나 기울어졌는지 각도를 구합니다. |
| ![plot x y 블록](Tutorial_KR_images/ch12_p149_fig03.png) | LED 화면에서 지정한 `(x, y)` 좌표의 LED를 켭니다. |
| ![round 블록](Tutorial_KR_images/ch12_p149_fig04.png) | 소수 부분이 있는 숫자를 가장 가까운 정수로 반올림합니다. |
| ![map 블록](Tutorial_KR_images/ch12_p149_fig05.png) | 한 범위의 숫자를 다른 범위의 숫자로 비례 변환(매핑)합니다. |
| ![clear screen 블록](Tutorial_KR_images/ch12_p149_fig06.png) | LED 화면의 모든 불빛을 끕니다. |
| ![constrain 블록](Tutorial_KR_images/ch12_p149_fig07.png) | 주어진 숫자가 지정한 최소~최대 범위 내에 있도록 제한합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/12.2_Gradienter` | `Gradienter.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 12.2 Mu 에디터 화면](Tutorial_KR_images/ch12_p150_fig01.png)

연결을 확인하고 코드를 micro:bit에 다운로드하면, micro:bit의 기울기에 따라 LED 매트릭스의 불빛 위치가 바뀝니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

def mapping(value):
    if value < -400:
        value = -400
    elif value > 400:
        value = 400
    value = (value + 400) / 200
    return int(value)

while True:
    value_x = accelerometer.get_x()
    value_y = accelerometer.get_y()
    x = mapping(value_x)
    y = mapping(value_y)
    display.clear()
    display.set_pixel(x, y, 9)
```

사용자 정의 `mapping()` 함수는 입력값을 `-400` ~ `400` 범위로 제한한 뒤 `0` ~ `4` 범위의 정수로 변환합니다.

```python
def mapping(value):
    if value < -400:
        value = -400
    elif value > 400:
        value = 400
    value = (value + 400) / 200
    return int(value)
```

가속도 센서의 X, Y축 값을 읽습니다. 반환 범위는 `-2000` ~ `2000`이지만, 이 프로젝트에서는 `-400` ~ `400` 구간만 사용하여 `mapping()` 함수로 `0` ~ `4` 좌표로 변환한 뒤 `(x, y)` 위치의 LED를 켭니다.

```python
while True:
    value_x = accelerometer.get_x()
    value_y = accelerometer.get_y()
    x = mapping(value_x)
    y = mapping(value_y)
    display.clear()
    display.set_pixel(x, y, 9)
```

##### 함수 참고 (Reference)

- **`display.clear()`**
  - 모든 LED의 밝기를 `0`(꺼짐)으로 설정합니다.
- **`display.set_pixel(x, y, 9)`**
  - `x`열, `y`행 위치의 LED 밝기를 설정합니다(밝기는 `0` ~ `9` 사이의 정수).
- **`accelerometer.get_x()`**
  - X축 방향의 가속도 측정값을 양수 또는 음수 정수(milli-g 단위)로 반환합니다. 기본 범위는 `±2g`(`±2000mg`)입니다.
- **`accelerometer.get_y()`**
  - Y축 방향의 가속도 측정값을 양수 또는 음수 정수(milli-g 단위)로 반환합니다. 기본 범위는 `±2g`(`±2000mg`)입니다.

---

## Chapter 13 가변저항 (Potentiometer)

이 장에서는 새로운 부품인 **가변저항(Potentiometer, 포텐셔미터)**에 대해 배웁니다.

### Project 13.1 가변저항 (Potentiometer)

이 프로젝트에서는 회전형 가변저항을 돌려 다양한 전압을 출력하고, micro:bit의 ADC로 그 값을 읽어 확인합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| 가변저항 (Potentiometer) | x1 | ![가변저항](Tutorial_KR_images/shared_26_xref1362.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M (Jumper F/M) | x3 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |

#### 부품 지식 (Component Knowledge)

##### ADC (아날로그-디지털 변환기, Analog-to-Digital Converter)

**ADC**는 전압과 같은 아날로그 신호를 1과 0으로 이루어진 디지털(이진) 값으로 변환하는 전자 집적회로입니다. micro:bit의 ADC 해상도는 **10비트**로, $2^{10} = 1024$단계의 분해능을 가지므로 입력 범위(3.3V)를 1024개의 구간으로 균등하게 나눕니다.

변환기의 분해능을 이용해 모든 아날로그 값을 하나의 디지털 값으로 대응시킬 수 있습니다. 따라서 ADC의 비트 수가 높을수록 아날로그 구간이 더 촘촘하게 나뉘며 변환 정밀도가 높아집니다.

![ADC 아날로그-디지털 계단식 변환 그래프](Tutorial_KR_images/ch13_p153_fig01.png)

- 구간 1: $0\text{V} \sim \frac{3.3}{1024}\text{V}$ 범위의 아날로그 전압 → 디지털 값 `0`
- 구간 2: $\frac{3.3}{1024}\text{V} \sim 2 \times \frac{3.3}{1024}\text{V}$ 범위의 아날로그 전압 → 디지털 값 `1`
- … 이와 같이 아날로그 신호 전체가 균등하게 분할됩니다.

##### 가변저항 (Potentiometer)

가변저항은 **3개의 단자**를 가진 저항 소자입니다. 지금까지 사용한 고정 저항과 달리 저항값을 자유롭게 조절할 수 있습니다. 가변저항은 주로 저항체(저항선 또는 탄소 피막)와 움직이는 접촉 브러시(와이퍼)로 구성됩니다. 브러시가 저항체를 따라 이동하면 출력 단자(3번 핀) 쪽의 저항값이 변하며, 회로 내 전압도 함께 변합니다. 아래 그림은 직선 슬라이드형 가변저항과 회로 기호입니다.

![슬라이드 가변저항 구조와 회로 기호](Tutorial_KR_images/ch13_p153_potentiometer.png)

가변저항의 1번 핀과 2번 핀 사이가 저항체이며, 3번 핀이 저항체에 닿아 움직이는 브러시에 연결되어 있습니다. 브러시가 1번 핀에서 2번 핀 쪽으로 이동하면 1번-3번 핀 사이의 저항값은 선형적으로 증가(최대 저항값까지)하고, 동시에 2번-3번 핀 사이의 저항값은 선형적으로 감소(0까지)합니다. 슬라이더가 정중앙에 있을 때는 1-3번 사이와 2-3번 사이의 저항값이 같습니다.

회로에서는 보통 저항체의 양 끝(1번, 2번 핀)을 전원의 양극과 음극에 연결하며, 브러시인 3번 핀을 움직여 전원 전압 범위 내의 원하는 가변 전압을 얻을 수 있습니다.

![가변저항 분압 회로도](Tutorial_KR_images/shared_27_xref1374.png)

##### 회전형 가변저항 (Rotary potentiometer)

회전형 가변저항과 직선형 가변저항은 기능은 완전히 같으며, 물리적으로 밀어서(슬라이드) 조작하는 대신 **돌려서(회전)** 조작한다는 점만 다릅니다.

![회전형 가변저항 실물](Tutorial_KR_images/ch13_p154_fig02.png)

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 13.1 회로도](Tutorial_KR_images/shared_27_xref1374.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 13.1 하드웨어 연결도](Tutorial_KR_images/ch13_p155_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/13.1_Potentiometer` | `Potentiometer.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 13.1 MakeCode 전체 화면](Tutorial_KR_images/ch13_p156_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드하고, 아래 그림처럼 `Show console Device`를 클릭합니다.

![MakeCode 시리얼 콘솔 열기](Tutorial_KR_images/ch13_p156_console_device.png)

가변저항 노브를 돌리면 시리얼 콘솔에 ADC 변환값(`convertValue`)과 전압값(`voltage`)이 출력되는 것을 볼 수 있습니다.

![가변저항 시리얼 콘솔 출력 결과](Tutorial_KR_images/ch13_p156_fig03.png)

`P0` 핀의 아날로그 입력값(`0` ~ `1023`)을 읽은 뒤, 이를 실제 전압값(`0` ~ `3.3V`)으로 환산합니다.

![아날로그 읽기 및 전압 변환 블록](Tutorial_KR_images/ch13_p157_fig01.png)

1초마다 `P0` 핀의 ADC 값과 계산된 전압값을 시리얼 포트로 출력합니다.

![ADC 값 및 전압 시리얼 출력 블록](Tutorial_KR_images/ch13_p157_fig02.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![analog read pin 블록](Tutorial_KR_images/ch13_p157_fig03.png) | 지정한 핀에서 아날로그 신호(`0` ~ `1023`)를 읽어옵니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/13.1_Potentiometer` | `Potentiometer.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 13.1 Mu 에디터 화면](Tutorial_KR_images/ch13_p158_fig01.png)

회로 연결이 올바른지 확인한 후 코드를 micro:bit에 다운로드합니다. Mu 에디터에서 **REPL**을 클릭하고 micro:bit의 리셋 버튼을 누른 뒤 가변저항을 돌리면, 아래와 같이 값의 변화가 출력됩니다.

![Mu 에디터 REPL 가변저항 출력 결과](Tutorial_KR_images/ch13_p158_fig03.png)

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    ADC = pin0.read_analog()
    voltage = ADC / 1023 * 3.3
    print("convertvalue: " + str(ADC) + " voltage: " + str(voltage))
    sleep(1000)
```

`P0` 핀의 아날로그 값(`0` ~ `1023`)을 읽어 전압(`0` ~ `3.3V`)으로 변환합니다.

```python
ADC = pin0.read_analog()
voltage = ADC / 1023 * 3.3
```

1초마다 ADC 변환값과 전압값을 출력합니다.

```python
print("convertvalue: " + str(ADC) + " voltage: " + str(voltage))
sleep(1000)
```

##### 함수 참고 (Reference)

- **`pin.read_analog()`**
  - 지정한 핀에서 아날로그 신호(`0` ~ `1023`)를 읽어옵니다.
- **`print()`**
  - 데이터를 출력하기 위한 파이썬 내장 함수입니다.

---

## Chapter 14 가변저항과 LED (Potentiometer and LED)

이 장에서는 가변저항과 LED를 결합한 종합 응용 프로젝트를 다룹니다.

### Project 14.1 은은한 조명 (Soft Light)

이 프로젝트에서는 가변저항으로 밝기를 조절할 수 있는 LED 조명을 만듭니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M | x4 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 M/M | x1 | ![점퍼선 M/M](Tutorial_KR_images/ch04_p058_fig06.png) |
| LED | x1 | ![LED](Tutorial_KR_images/shared_05_xref747.png) |
| 저항 220Ω | x1 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |
| 가변저항 (Potentiometer) | x1 | ![가변저항](Tutorial_KR_images/shared_26_xref1362.png) |

#### 회로 연결 (Circuit)

이 회로에서 가변저항의 양 끝 단자(1번, 2번)는 전원의 양극(3.3V)과 음극(GND)에 각각 연결하고, 가운데 단자(3번)는 micro:bit의 `P0` 핀에 연결합니다.

##### 회로도 (Schematic diagram)

![Project 14.1 회로도](Tutorial_KR_images/ch14_p161_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

`P1` 핀은 LED의 긴 다리(양극)에 연결하고, LED의 짧은 다리(음극)는 220Ω 저항을 거쳐 GND에 연결합니다.

![Project 14.1 하드웨어 연결도](Tutorial_KR_images/ch14_p161_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/14.1_SoftLight` | `SoftLight.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 14.1 MakeCode 전체 화면](Tutorial_KR_images/ch14_p162_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드한 뒤 가변저항을 돌리면 LED의 밝기가 부드럽게 변하는 것을 볼 수 있습니다.

`P0` 핀의 아날로그 입력값을 읽어, 그와 동일한 아날로그(PWM) 값을 `P1` 핀으로 출력합니다.

![P0 아날로그 입력값을 P1에 바로 출력하는 블록](Tutorial_KR_images/ch14_p162_fig02.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/14.1_SoftLight` | `SoftLight.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 14.1 Mu 에디터 화면](Tutorial_KR_images/ch14_p163_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드한 뒤 가변저항을 돌리면 LED 밝기가 변합니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    pin1.write_analog(pin0.read_analog())
```

`P0` 핀의 아날로그 전압값을 읽어 그대로 `P1` 핀의 아날로그(PWM) 출력값으로 전달합니다.

```python
pin1.write_analog(pin0.read_analog())
```

---

### Project 14.2 다채로운 은은한 조명 (Multicolored Soft Light)

이 프로젝트에서는 가변저항을 돌려 **RGB LED**의 색상을 자유롭게 제어합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 회전형 가변저항 (Rotary potentiometer) | x1 | ![가변저항](Tutorial_KR_images/shared_26_xref1362.png) |
| RGB LED | x1 | ![RGB LED](Tutorial_KR_images/ch07_p083_fig05.png) |
| 점퍼선 F/M | x6 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 M/M | x1 | ![점퍼선 M/M](Tutorial_KR_images/ch04_p058_fig06.png) |
| 저항 220Ω | x3 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 14.2 회로도](Tutorial_KR_images/ch14_p165_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

RGB LED의 가장 긴 핀(공통 양극)을 **3.3V** 전원에 연결합니다.

![Project 14.2 하드웨어 연결도](Tutorial_KR_images/ch14_p165_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/14.2_ColorfulSoftLight` | `ColorfulSoftLight.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 14.2 MakeCode 전체 화면](Tutorial_KR_images/ch14_p166_fig01.png)

코드를 micro:bit에 다운로드하고 가변저항을 돌리면 RGB LED의 색상이 연속적으로 변하는 것을 볼 수 있습니다.

먼저 가변저항(`P3` 핀)의 아날로그 입력값(`0`~`1023`)을 색상 각도 범위(`0`~`360`)로 매핑합니다.

![P3 아날로그 값을 0~360 색상 각도로 매핑하는 블록](Tutorial_KR_images/ch14_p166_fig02.png)

HSL 색상 체계를 RGB 색상 체계로 변환하여 현재 색상 각도에 해당하는 RGB 값을 `RGBColor` 변수에 저장합니다.

![HSL을 RGBColor로 변환하는 블록](Tutorial_KR_images/ch14_p166_fig03.png)

`RGBColor`의 하위 8비트를 `blue`, 가운데 8비트를 `green`, 상위 8비트를 `red` 변수에 각각 분리하여 저장합니다.

![RGB 채널 분리 블록](Tutorial_KR_images/ch14_p167_fig01.png)

이 키트의 RGB LED는 공통 양극(+) 타입이므로 음극 핀을 로우 레벨 쪽으로 낮출수록 밝아집니다. 따라서 `red`, `green`, `blue` 값(`0`~`255`)을 아날로그 출력 범위(`1023`~`0`)로 변환합니다.

![RGB 0~255 값을 아날로그 1023~0으로 매핑하는 블록](Tutorial_KR_images/shared_12_xref968.png)

변환한 `red`, `green`, `blue` 아날로그 값을 각각 `P2`, `P1`, `P0` 핀에 출력하여 LED 색상을 변경합니다.

![P2, P1, P0 핀에 RGB 값 출력 블록](Tutorial_KR_images/ch14_p167_fig03.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/14.2_ColorfulSoftLight` | `ColorfulSoftLight.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 14.2 Mu 에디터 화면](Tutorial_KR_images/ch14_p168_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드한 뒤 가변저항을 돌리면 RGB LED 색상이 바뀝니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

display.off()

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
    value = map(pin3.read_analog(), 0, 1023, 0, 360)
    red, green, blue = HSL_RGB(value)
    red = map(red, 0, 255, 1023, 0)
    green = map(green, 0, 255, 1023, 0)
    blue = map(blue, 0, 255, 1023, 0)
    pin2.write_analog(red)
    pin1.write_analog(green)
    pin0.write_analog(blue)
```

`P3` 핀은 micro:bit 내장 LED 매트릭스와 공유되므로 `display.off()`로 LED 화면을 꺼야 사용할 수 있습니다. 사용자 정의 `map()` 함수는 숫자 범위를 변환합니다.

```python
display.off()
def map(value, fromLow, fromHigh, toLow, toHigh):
    return (toHigh - toLow) * (value - fromLow) / (fromHigh - fromLow) + toLow
```

`HSL_RGB()` 함수는 현재 색상 각도(HSL)를 `(red, green, blue)` 값으로 변환합니다. 이후 무한 반복문에서 `P3` 핀의 아날로그 값을 읽어 0~360° 색상 각도로 변환하고, 대응하는 RGB 값을 `1023`~`0`으로 반전 매핑하여 `P2`, `P1`, `P0` 핀에 출력합니다.

---

### Project 14.3 무지개 조명 (Rainbow Light)

이 프로젝트에서는 가변저항을 돌려 **Freenove 8 RGB LED 모듈(Neopixel)**의 무지개 색상 링을 회전시킵니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x2 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| Freenove 8 RGB LED 모듈 | x1 | ![Freenove 8 RGB LED Module](Tutorial_KR_images/ch08_p098_fig05.png) |
| 점퍼선 F/M | x3 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 F/F | x3 | ![점퍼선 F/F](Tutorial_KR_images/ch03_p051_fig03.png) |
| 가변저항 (Potentiometer) | x1 | ![가변저항](Tutorial_KR_images/shared_26_xref1362.png) |

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 14.3 회로도](Tutorial_KR_images/ch14_p172_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 14.3 하드웨어 연결도](Tutorial_KR_images/ch14_p172_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/14.3_RainbowLight` | `RainbowLight.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 14.3 MakeCode 전체 화면](Tutorial_KR_images/ch14_p173_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드한 뒤 가변저항을 돌리면 8 RGB LED 모듈의 무지개 색상 링이 함께 회전합니다.

먼저 RGB LED 모듈의 핀 번호, LED 개수, LED 타입을 설정합니다.

![Neopixel 초기화 블록](Tutorial_KR_images/ch14_p173_fig02.png)

가변저항의 아날로그 값(`0`~`1023`)을 읽어 `0`~`360` 범위의 색상 각도로 매핑합니다.

![가변저항 아날로그 값 매핑 블록](Tutorial_KR_images/ch14_p173_fig03.png)

`for` 반복문 안에서 인접한 두 LED 사이의 색상(Hue) 차이를 `45°`로 설정합니다. 기준 각도가 변할 때 각 LED가 이전 LED의 색을 이어받으며 HSL 값을 RGB 값으로 변환해 무지개 링 효과를 구현합니다.

![8개 LED 무지개 색상 계산 및 출력 블록](Tutorial_KR_images/ch14_p173_fig04.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/14.3_RainbowLight` | `RainbowLight.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 14.3 Mu 에디터 화면](Tutorial_KR_images/ch14_p174_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드한 뒤 가변저항을 돌리면 RGB LED 모듈의 무지개 링이 회전합니다.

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
    for i in range(0, 8):
        value = pin1.read_analog() / 1023 * 360 + i * 45
        if value > 360:
            value = value - 360
        red, green, blue = HSL_RGB(value)
        np[i] = (red, green, blue)
    np.show()
```

`np = neopixel.NeoPixel(pin0, 8)`로 8 RGB LED 모듈의 데이터 핀과 개수를 설정하고, `for` 반복문에서 `pin1`의 가변저항 값을 0~360° 각도로 변환한 뒤 각 LED마다 `i * 45`도를 더해 `HSL_RGB()`로 색상을 계산하고 `np.show()`로 출력합니다.

---

## Chapter 15 조도 센서 (Light Sensor)

이 장에서는 micro:bit의 **내장 조도 센서**와 외부 부품인 **포토레지스터(광저항, Photoresistor)**에 대해 배웁니다.

### Project 15.1 내장 조도 센서 (Built-in Light Sensor)

이 프로젝트에서는 micro:bit의 내장 조도 센서를 사용해 주변 빛의 밝기를 측정합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |

#### 부품 지식 (Component Knowledge)

##### 내장 조도 센서 (Light sensor)

micro:bit는 전면의 **LED 매트릭스**를 통해 주변 빛의 세기를 감지합니다. 순방향 바이어스(Forward bias) 모드에서는 LED 화면이 디스플레이로 동작하고, 역방향 바이어스(Reverse bias) 모드에서는 주변 광량을 측정하는 기본 조도 센서로 동작합니다.

![micro:bit LED 매트릭스 조도 센서](Tutorial_KR_images/shared_29_xref1482.png)

#### 회로 연결 (Circuit)

micro USB 케이블로 micro:bit와 PC를 연결합니다.

##### 하드웨어 연결도 (Hardware connection)

![Project 15.1 USB 연결도](Tutorial_KR_images/ch10_p123_usb_connect.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/15.1_LightIntensityMeter` | `LightIntensityMeter.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 15.1 MakeCode 전체 화면](Tutorial_KR_images/ch15_p178_fig02.png)

연결을 확인하고 코드를 micro:bit에 다운로드한 뒤 시리얼 콘솔을 열면 측정된 빛의 세기를 확인할 수 있습니다. 손으로 LED 화면을 가리거나 빛을 더 강하게 비추면 값이 변합니다. 측정값의 범위는 `0`~`255`이며 `0`은 어두움, `255`는 가장 밝음을 의미합니다.

![LED 화면 가리기 vs 빛 비추기 테스트](Tutorial_KR_images/ch15_p179_light_demo.png)

![조도 센서 시리얼 콘솔 그래프](Tutorial_KR_images/ch15_p179_fig04.png)
![조도 센서 시리얼 콘솔 텍스트](Tutorial_KR_images/ch15_p179_fig05.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![light level 블록](Tutorial_KR_images/ch15_p179_fig06.png) | 주변 환경의 밝기(조도)를 감지합니다. `0`은 완전히 어두운 상태, `255`는 매우 밝은 상태를 의미합니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/15.1_LightIntensityMeter` | `LightIntensityMeter.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 15.1 Mu 에디터 화면](Tutorial_KR_images/shared_32_xref1500.png)

연결을 확인하고 코드를 micro:bit에 다운로드한 뒤 시리얼 콘솔(REPL)을 엽니다. LED 화면을 손으로 가리거나 빛을 비추면 `0`~`255` 범위의 조도 값이 실시간으로 변합니다.

![LED 화면 가리기 vs 빛 비추기 테스트](Tutorial_KR_images/ch15_p179_light_demo.png)

![Mu 에디터 REPL 조도 출력 결과](Tutorial_KR_images/ch15_p181_fig02.png)

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    item = display.read_light_level()
    print(item)
```

##### 함수 참고 (Reference)

- **`display.read_light_level()`**
  - 디스플레이 LED를 역방향 바이어스 모드로 사용하여 화면에 떨어지는 빛의 양을 감지하고, `0`~`255` 사이의 정수로 반환합니다. 값이 클수록 주변이 밝습니다.

---

### Project 15.2 야간 조명 (Night Light)

이 프로젝트에서는 **포토레지스터(광저항, CdS 센서)**를 사용하여 주변이 어두워지면 자동으로 켜지는 **야간 조명(Night Light)**을 만듭니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M | x4 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 점퍼선 M/M | x1 | ![점퍼선 M/M](Tutorial_KR_images/ch04_p058_fig06.png) |
| 포토레지스터 (Photoresistor) | x1 | ![포토레지스터](Tutorial_KR_images/ch15_p182_fig09.png) |
| LED | x1 | ![LED](Tutorial_KR_images/shared_05_xref747.png) |
| 저항 10kΩ | x1 | ![저항 10kΩ](Tutorial_KR_images/shared_09_xref817.png) |
| 저항 220Ω | x1 | ![저항 220Ω](Tutorial_KR_images/shared_06_xref745.png) |

#### 부품 지식 (Component Knowledge)

##### 포토레지스터 (Photoresistor, 광저항)

포토레지스터는 빛에 민감하게 반응하는 저항 소자입니다. 수광면에 빛이 많이 닿을수록 저항값이 작아지며, 주변 빛의 밝기에 따라 저항값이 변합니다. 이러한 특성을 이용해 포토레지스터로 빛의 세기를 측정할 수 있습니다. 포토레지스터의 실물과 회로 기호는 다음과 같습니다.

![포토레지스터 실물과 회로 기호](Tutorial_KR_images/ch15_p183_fig01.png)

포토레지스터의 저항값 변화를 감지하기 위해 주로 아래와 같은 분압 회로를 사용합니다.

![포토레지스터 분압 감지 회로](Tutorial_KR_images/ch15_p183_fig02.png)

위 회로에서 빛의 세기 변화에 따라 포토레지스터의 저항값이 변하면, 포토레지스터와 저항 R1 사이의 전압도 함께 변합니다. 따라서 이 지점의 전압을 측정하여 주변 빛의 세기를 알아낼 수 있습니다.

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 15.2 회로도](Tutorial_KR_images/ch15_p184_fig01.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 15.2 하드웨어 연결도](Tutorial_KR_images/ch15_p184_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/15.2_NightLight` | `NightLight.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 15.2 MakeCode 전체 화면](Tutorial_KR_images/ch15_p185_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드합니다. 손으로 포토레지스터를 가리면(어두워지면) LED가 켜지고, 손을 치우면 LED가 꺼집니다.

![포토레지스터를 손으로 가릴 때 LED 점등](Tutorial_KR_images/ch15_p185_nightlight_demo.png)

먼저 `P0` 핀의 아날로그 전압값을 읽습니다.

![P0 아날로그 읽기 블록](Tutorial_KR_images/ch15_p186_fig01.png)

읽어온 아날로그 값이 `400` 이상이면 빛이 가려진(어두운) 상태로 판단하여 `P1`에 `1`을 출력해 LED를 켜고, 그렇지 않으면 `0`을 출력해 LED를 끕니다.

![기준값 400 비교 및 LED 제어 블록](Tutorial_KR_images/ch15_p186_fig02.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/15.2_NightLight` | `NightLight.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 15.2 Mu 에디터 화면](Tutorial_KR_images/ch15_p187_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드합니다. 손으로 포토레지스터를 가리면 LED가 켜지고, 손을 치우면 LED가 꺼집니다.

![포토레지스터를 손으로 가릴 때 LED 점등](Tutorial_KR_images/ch15_p185_nightlight_demo.png)

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    value = pin0.read_analog()
    if value >= 400:
        pin1.write_digital(1)
    else:
        pin1.write_digital(0)
```

`P0` 핀의 아날로그 값을 읽어 `value`에 저장합니다.

```python
value = pin0.read_analog()
```

읽은 값이 `400` 이상이면 어두운 상태로 판단해 LED를 켜고, 그렇지 않으면 LED를 끕니다.

```python
if value >= 400:
    pin1.write_digital(1)
else:
    pin1.write_digital(0)
```

---

## Chapter 16 온도 센서 (Temperature Sensor)

이 장에서는 micro:bit의 **내장 온도 센서**와 외부 부품인 **서미스터(Thermistor, 열저항)**에 대해 배웁니다.

### Project 16.1 내장 온도 센서 (Built-in Temperature Sensor)

이 프로젝트에서는 micro:bit에 내장된 온도 센서로 온도를 측정해 LED 매트릭스에 표시합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |

#### 회로 연결 (Circuit)

micro USB 케이블로 micro:bit와 PC를 연결합니다.

##### 하드웨어 연결도 (Hardware connection)

![Project 16.1 USB 연결도](Tutorial_KR_images/ch10_p123_usb_connect.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/16.1_BuiltInThermometer` | `BuiltInThermometer.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 16.1 MakeCode 전체 화면](Tutorial_KR_images/ch16_p190_fig01.png)

연결을 확인하고 코드를 micro:bit에 다운로드하면 LED 도트 매트릭스 화면에 현재 감지된 온도가 표시됩니다.

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![temperature 블록](Tutorial_KR_images/ch16_p190_fig02.png) | 현재 주변 환경의 온도를 감지합니다. 온도는 섭씨(℃) 단위로 측정됩니다. |

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/16.1_BuiltInThermometer` | `BuiltInThermometer.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 16.1 Mu 에디터 화면](Tutorial_KR_images/ch16_p191_fig01.png)

연결을 확인하고 코드를 micro:bit에 다운로드하면 LED 도트 매트릭스에 현재 온도가 스크롤되어 표시됩니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *

while True:
    display.scroll(temperature())
```

감지된 온도를 LED 도트 매트릭스에 스크롤하여 표시합니다.

```python
display.scroll(temperature())
```

##### 함수 참고 (Reference)

- **`temperature()`**
  - micro:bit의 온도를 섭씨(℃) 단위로 반환합니다.
- **`display.scroll()`**
  - 문자열이나 숫자를 LED 화면 가로 방향으로 스크롤하며 표시합니다.

---

### Project 16.2 서미스터 (Thermistor)

이 프로젝트에서는 외부 **서미스터(Thermistor)**를 이용해 주변 온도를 측정합니다.

#### 부품 목록 (Component List)

| 부품명 | 수량 | 이미지 |
| :--- | :---: | :---: |
| micro:bit | x1 | ![micro:bit](Tutorial_KR_images/shared_01_xref405.png) |
| 확장 보드 (Extension board) | x1 | ![확장 보드](Tutorial_KR_images/shared_02_xref422.png) |
| 브레드보드 (Breadboard) | x1 | ![브레드보드](Tutorial_KR_images/shared_03_xref742.png) |
| USB 케이블 (USB cable) | x1 | ![USB 케이블](Tutorial_KR_images/shared_04_xref574.png) |
| 점퍼선 F/M | x3 | ![점퍼선 F/M](Tutorial_KR_images/shared_07_xref743.png) |
| 서미스터 (Thermistor) | x1 | ![서미스터](Tutorial_KR_images/ch16_p192_fig07.png) |
| 저항 10kΩ | x1 | ![저항 10kΩ](Tutorial_KR_images/shared_09_xref817.png) |

#### 부품 지식 (Component Knowledge)

##### 서미스터 (Thermistor)

서미스터는 **온도에 민감한 저항** 소자입니다. 주변 온도 변화를 감지하면 서미스터의 저항값이 변하므로, 이 특성을 이용해 온도를 측정할 수 있습니다. 서미스터의 실물과 회로 기호는 다음과 같습니다.

![서미스터 실물과 회로 기호](Tutorial_KR_images/ch16_p193_fig01.png)

서미스터의 저항값과 온도 사이의 관계식은 다음과 같습니다:

$$R_t = R \cdot \exp\left[B \cdot \left(\frac{1}{T_2} - \frac{1}{T_1}\right)\right]$$

여기서:
- $R_t$: 온도 $T_2$에서의 서미스터 저항값
- $R$: 기준 온도 $T_1$에서의 서미스터 공칭 저항값
- $\exp[n]$: 자연상수 $e$의 $n$제곱 ($e^n$)
- $B$: 서미스터 열지수(B 상수)
- $T_1, T_2$: 절대 온도(켈빈, K). $\text{켈빈 온도} = 273.15 + \text{섭씨 온도}$

본 키트의 서미스터 파라미터는 $B = 3950$, $R = 10\text{k}\Omega$, $T_1 = 25^\circ\text{C} (298.15\text{K})$입니다.

서미스터의 회로 연결 방식은 포토레지스터와 유사한 분압 회로를 사용합니다.

![서미스터 분압 회로도](Tutorial_KR_images/shared_35_xref1580.png)

micro:bit의 아날로그 핀으로 측정한 전압값으로부터 서미스터 저항값 $R_t$를 구한 뒤, 위 식을 역으로 정리한 아래 공식으로 온도를 계산할 수 있습니다:

$$T_2 = \frac{1}{\frac{1}{T_1} + \frac{\ln(R_t / R)}{B}}$$

#### 회로 연결 (Circuit)

##### 회로도 (Schematic diagram)

![Project 16.2 회로도](Tutorial_KR_images/shared_35_xref1580.png)

##### 하드웨어 연결도 (Hardware connection)

![Project 16.2 하드웨어 연결도](Tutorial_KR_images/ch16_p194_fig02.png)

#### 블록 코드 (Block code)

먼저 MakeCode를 열고 아래 경로의 `.hex` 파일을 가져옵니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| HEX 파일 | `Projects/BlockCode/16.2_ExternalThermometer` | `ExternalThermometer.hex` |

가져오기가 완료되면 다음과 같은 블록 코드가 표시됩니다.

![Project 16.2 MakeCode 전체 화면](Tutorial_KR_images/ch16_p195_fig01.png)

회로 연결이 올바른지 확인하고 코드를 micro:bit에 다운로드하면 LED 도트 매트릭스에 측정된 온도가 표시됩니다.

> **참고:** 서미스터로 측정한 온도와 micro:bit 내장 온도 센서로 측정한 온도 사이에는 약간의 차이가 있을 수 있습니다. 이는 사용하는 하드웨어와 부품 제조 공차 때문이며 정상 범위 내의 오차입니다.

서미스터에서 측정한 온도 데이터를 가져와 반올림한 뒤 LED 화면에 출력합니다.

![서미스터 온도 읽기 및 표시 블록](Tutorial_KR_images/ch16_p195_fig02.png)

##### 블록 참고 (Reference)

| 블록 | 기능 |
| :---: | :--- |
| ![Freenove 서미스터 온도 블록](Tutorial_KR_images/ch16_p195_fig03.png) | **Freenove 확장(Extension)** 블록에 포함되어 있으며, 서미스터로 측정한 온도 데이터를 가져옵니다. |

##### Freenove 확장 기능 추가 방법 (Extensions)

새 프로젝트에서 Freenove 확장 블록을 추가하려면 아래 순서를 따르세요.

1. 블록 메뉴 하단의 **Advanced(고급)**를 클릭해 목록을 펼친 뒤 **Extensions(확장)**를 클릭합니다.

![MakeCode Advanced 및 Extensions 클릭](Tutorial_KR_images/ch16_p196_ext_step12.png)

2. 검색창에 `https://github.com/Freenove/Makecode-Extension-Starter-Kit.git`을 입력하여 검색합니다.

![Freenove 확장 URL 검색](Tutorial_KR_images/ch16_p196_ext_step3.png)

3. 검색된 **Freenove** 확장 카드를 클릭해 추가합니다.

![Freenove 확장 클릭하여 추가](Tutorial_KR_images/ch16_p197_ext_step4.png)

4. 블록 메뉴에 **Freenove** 카테고리가 추가되면 완료입니다.

![Freenove 확장 추가 완료](Tutorial_KR_images/ch16_p197_ext_done.png)

#### 파이썬 코드 (Python code)

Mu 에디터로 아래 경로의 `.py` 파일을 엽니다.

| 파일 유형 | 경로 | 파일명 |
| :--- | :--- | :--- |
| Python 파일 | `Projects/PythonCode/16.2_ExternalThermometer` | `ExternalThermometer.py` |

파일을 성공적으로 불러오면 다음과 같이 표시됩니다.

![Project 16.2 Mu 에디터 화면](Tutorial_KR_images/ch16_p198_fig01.png)

회로 연결을 확인하고 코드를 micro:bit에 다운로드하면 LED 도트 매트릭스에 감지된 온도가 표시됩니다.

전체 프로그램 코드는 다음과 같습니다:

```python
from microbit import *
import math

while True:
    adcValue = pin0.read_analog()
    V = adcValue * 3.3 / 1023.0
    Rt = V / ((3.3 - V) / 10)
    tempC = (1 / (1 / (273.15 + 25) + math.log(Rt / 10) / 3950)) - 273.15
    display.scroll(round(tempC))
```

서미스터의 아날로그 전압값을 읽어 서미스터의 저항값(`Rt`)을 계산합니다.

```python
adcValue = pin0.read_analog()
V = adcValue * 3.3 / 1023.0
Rt = V / ((3.3 - V) / 10)
```

계산한 저항값을 바탕으로 부품 지식에서 다룬 공식을 적용해 현재 섭씨 온도(`tempC`)를 구하고 반올림하여 LED 도트 매트릭스에 표시합니다.

```python
tempC = (1 / (1 / (273.15 + 25) + math.log(Rt / 10) / 3950)) - 273.15
display.scroll(round(tempC))
```
