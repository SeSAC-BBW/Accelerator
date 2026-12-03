# 🏎️ Accelerator Control System

본 저장소는 **SeSAC Mobility Embedded Training Program**의 **Brake-by-Wire(BBW)** 프로젝트 중 가속 제어 및 시스템 상태 모니터링 로직을 담당

## 💻 개발 환경

| 항목 | 상세 내용 |
| :--- | :--- |
| **OS** | Windows 10 |
| **IDE** | Arduino IDE 2.3.6 |
| **Language** |  C/C++ (Arduino) |
| **Library** | `LiquidCrystal_I2C`, `SoftwareSerial`, `Wire` |
| **Hardware** | Arduino Uno R3, I2C 1602 LCD, Potentiometer, Motor Shield R3, Encoder Motor |

## 📌 주요 기능

* **실시간 시동 제어:** STM32 보드로부터 시리얼 데이터를 수신하여 릴레이를 통해 전원을 제어하고 시스템의 Engine ON/OFF 상태를 관리

* **정밀 모터 가속:** 가변저항 센서 값을 읽어 모터 쉴드의 PWM 속도를 제어하며, 엔진 상태에 따라 즉각적인 브레이크 모드를 활성화

* **RPM 및 상태 모니터링:** 2상 엔코더와 인터럽트를 사용하여 실시간 RPM을 계산하고, I2C LCD에 현재 엔진 상태와 속도를 출력

* **서보 트리거 신호:** 특정 브레이크 임계치 도달 시(BRAKE OVER 4000) 외부 STM32 장치로 제어 신호를 전송



## 🛠 하드웨어 구성 (Pin Map)

| 구분 | 기능 | 핀 번호 | I/O | 상세 설명 |
| :---: | :--- | :---: | :---: | :--- |
| **Control** | 릴레이 제어 (Relay) | **D4** | Output | STM32-B 전원 공급 제어 |
| **Control** | 서보 신호 (Trigger) | **D6** | Output | **STM32-B**의 PB13으로 비상 제동 신호 전송 |
| **Motor** | 속도 제어 (PWM) | **D3** | Output | 모터 출력 강도 조절 |
| **Motor** | 방향 제어 (DIR) | **D12** | Output | 모터 회전 방향 설정 |
| **Motor** | 브레이크 (Brake) | **D9** | Output | 모터 잠금 및 해제 제어 |
| **Sensor** | 가변저항 (Pot) | **A2** | Input | 가속 페달 입력값 수신 |
| **Sensor** | 엔코더 A상 (Red) | **D2** | Input | **Interrupt** (RPM 측정) |
| **Sensor** | 엔코더 B상 (Yellow) | **D5** | Input | 회전 방향 판별 |
| **Comm.** | UART RX | **D7** | Input | **STM32-A**의 PC10(TX)와 연결되어 수신 (SoftwareSerial) |
| **Comm.** | LCD I2C (SDA/SCL) | **SDA/SCL** | I2C | 시스템 상태 실시간 표시 (Addr: 0x27) |


## 📂 폴더 구조 (Folder Structure)

* `sketch_jan14_accel/`: 가속 제어 아두이노 메인 소스 코드 폴더
* `libraries/`: `LiquidCrystal_I2C` 등 필수 외부 라이브러리 폴더

## 📝 리팩토링 기록 (2026-12)

* 시연 당시 코드는 태그 `demo-2026-01`에 그대로 보존
* 동작을 바꾸지 않는 범위에서 숫자 상수에 이름을 붙이고 주석 수정, 빌드 산출물(.o) 추적 해제
* Arduino 함수를 흉내 낸 PC 환경에서 원본과 같은 입력으로 실행해 출력 기록이 같음을 확인
* 실제 Arduino 컴파일과 보드 실측은 하지 않음
