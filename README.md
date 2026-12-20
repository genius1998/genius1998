<div align="center">

# 안녕하세요, 임베디드 개발자 김인규입니다 👋

**움직이는 것 아래, 칩 안까지 내려가 보는 임베디드 개발자**<br/>
펌웨어에서 리눅스 커널, FPGA에 RISC-V CPU를 올리고 저장 회로까지 만들어 봤습니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-0A0A0A?style=for-the-badge&logo=githubpages&logoColor=white)](https://genius1998.github.io/embedded_portfolio/)
[![Email](https://img.shields.io/badge/effort98@naver.com-005FED?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:effort98@naver.com)
[![Blog](https://img.shields.io/badge/Blog-03C75A?style=for-the-badge&logo=naver&logoColor=white)](https://blog.naver.com/effort1998_)

</div>

## 🙋 About Me

- 🔧 **MCU 펌웨어**: STM32로 4ms 주기 제어 루프를 돌리는 2륜 밸런싱 로봇을 혼자 만들었습니다.
- 🤖 **로봇·엣지 AI**: Jetson Nano 로봇이 선을 따라 달리며 콘을 피하고 큐브를 분리수거하도록 Isaac Sim 디지털 트윈에서 개발했습니다.
- 💾 **FPGA · SSD**: FPGA 칩 하나에 오픈소스 RISC-V CPU(PicoRV32)와 NAND 전용 회로를 함께 넣어, 실물 NAND 플래시에 사진을 저장하는 미니 SSD를 만들었습니다.
- 🐧 **임베디드 리눅스**: 공식 드라이버 없이 Raspberry Pi 5의 GPIO 레지스터를 직접 제어하는 커널 모듈을 만들었습니다.
- 🎓 국립금오공과대학교 전자공학부 반도체시스템전공 졸업 (2026.02)
- 📚 SSAFY 16기 임베디드 트랙 교육 중 (2026.07 – 2027.06 예정)

## 🛠 Tech Stack

| 분야 | 기술 |
|---|---|
| **Language** | ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Verilog](https://img.shields.io/badge/Verilog_HDL-555555?style=flat-square) |
| **MCU · Board** | ![STM32](https://img.shields.io/badge/STM32_HAL-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white) ![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi_5-A22846?style=flat-square&logo=raspberrypi&logoColor=white) ![Jetson](https://img.shields.io/badge/Jetson_Nano-76B900?style=flat-square&logo=nvidia&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ![FPGA](https://img.shields.io/badge/FPGA_Tang_Nano_9K-555555?style=flat-square) ![RISC-V](https://img.shields.io/badge/RISC--V_PicoRV32-283272?style=flat-square&logo=riscv&logoColor=white) |
| **Interface** | ![I2C](https://img.shields.io/badge/I2C-2E3440?style=flat-square) ![SPI](https://img.shields.io/badge/SPI-2E3440?style=flat-square) ![UART](https://img.shields.io/badge/UART-2E3440?style=flat-square) ![PWM](https://img.shields.io/badge/Timer·PWM·Encoder-2E3440?style=flat-square) ![GPIO](https://img.shields.io/badge/GPIO·EXTI-2E3440?style=flat-square) ![NAND](https://img.shields.io/badge/SPI_NAND_Flash-2E3440?style=flat-square) |
| **Embedded Linux** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Kernel Module](https://img.shields.io/badge/Kernel_Module·ioctl-333333?style=flat-square&logo=linux&logoColor=white) ![pthread](https://img.shields.io/badge/pthread·Signal-333333?style=flat-square) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white) |
| **Robotics · AI** | ![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white) ![MoveIt2](https://img.shields.io/badge/MoveIt2-22314E?style=flat-square) ![Isaac Sim](https://img.shields.io/badge/Isaac_Sim-76B900?style=flat-square&logo=nvidia&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) |
| **IoT · Tools** | ![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white) ![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?style=flat-square&logo=nodered&logoColor=white) ![STM32CubeIDE](https://img.shields.io/badge/STM32CubeIDE-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

## 📌 Main Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://genius1998.github.io/embedded_portfolio/projects/balance-bot/"><img src="https://genius1998.github.io/embedded_portfolio/images/balance-bot/demo.webp" width="100%" alt="STM32 2륜 밸런싱 로봇"/></a>

**[STM32 2륜 밸런싱 로봇](https://github.com/genius1998/balance-bot)** · 2026.08 – 09 · 개인

MPU6050 기울기를 상보필터로 구하고 4ms(250Hz)마다 PID로 모터를 제어해 스스로 서는 로봇. 모터 노이즈로 멈춘 I2C 버스를 스타 접지와 SCL 9클럭 복구로 해결.

`C` `STM32 HAL` `I2C` `PWM 20kHz` `Encoder` `PID`
</td>
<td width="50%" valign="top">
<a href="https://genius1998.github.io/embedded_portfolio/projects/jetson-nano-road-following/"><img src="https://genius1998.github.io/embedded_portfolio/images/others/jetson-road/result.webp" width="100%" alt="Jetson Nano 콘 회피·큐브 분리수거"/></a>

**[Jetson Nano 콘 회피·큐브 분리수거](https://github.com/genius1998/jetank-isaacsim-simulator)** · 2026.11

선 따라가기 로봇을 Isaac Sim 디지털 트윈으로 옮겨 콘 회피와 색상 큐브 분리수거를 개발. 시뮬레이터에서 평균 이탈 17.0cm → 0.72cm, 콘 회피 24바퀴 충돌 0.

`Jetson Nano` `PyTorch` `ResNet-18` `Isaac Sim` `OpenCV` `IK`
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://genius1998.github.io/embedded_portfolio/#project/real-nand-mini-ssd"><img src="https://genius1998.github.io/embedded_portfolio/images/mini-ssd/fpga-upload.webp" width="100%" alt="FPGA·RISC-V 기반 미니 SSD"/></a>

**[FPGA·RISC-V 기반 미니 SSD](https://github.com/genius1998/fpga-riscv-mini-ssd)** · 2026.12 · 개인

FPGA 하나에 오픈소스 RISC-V CPU와 NAND 전용 회로(Verilog)를 넣고 실물 NAND 칩을 연결해 사진을 저장하는 SSD. 전용 회로가 2KB 전송을 CPU보다 8배 이상 빠르게(10ms → 1.2ms) 처리. 같은 FTL의 STM32 버전으로 저장 중 선을 뽑아도 이어서 저장되는지 시험.

`FPGA` `Verilog` `RISC-V` `C` `SPI NAND` `FTL`
</td>
<td width="50%" valign="top">

**이 세 프로젝트를 고른 이유**

모두 실물 보드를 직접 다뤄 본 프로젝트입니다. Jetson은 실물로 선 따라가기를 만든 뒤, 콘 회피와 분리수거를 Isaac Sim 디지털 트윈에서 개발했습니다.

- 🔧 **펌웨어**: 1초에 250번 기울기를 재고 바퀴를 돌림
- 🤖 **로봇·AI**: 카메라로 길을 보고 피해 감
- 💾 **칩 안의 회로**: CPU와 전용 회로를 FPGA에 직접 배치

</td>
</tr>
</table>

## 🧩 Other Work

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [Raspberry Pi 5 GPIO 커널 드라이버](https://genius1998.github.io/embedded_portfolio/#others/rpi5-gpio-driver) | 공식 드라이버 없이 RP1 레지스터를 ioremap으로 제어, ioctl 인터페이스 직접 설계, 실보드 자동 점검 23/23 통과 | `Kernel Module` `ioctl` `hrtimer` `spinlock` |
| [ROS 2 쓰레기 수거·분리배출 로봇](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12288895) | 3인 팀 졸업 프로젝트, 로봇팔·그리퍼 제어 담당. 학술대회 논문 제1저자 발표 | `ROS 2` `MoveIt2` `Action` |
| [가상 SSD Test Shell](https://github.com/genius1998/virtual-ssd-test-shell) | nandsim 가상 NAND 위 FTL + 자동 검증 셸. 덮어쓰기 2,000회 불일치 0, WAF 1.097 | `C` `Linux MTD` `FTL` |
| [Signal 기반 펌웨어 제어 시스템](https://github.com/genius1998/signal-mining-firmware) | 시그널로 작업 스레드를 관리하고 워치독이 멈춤을 감지해 재시작 | `C` `pthread` `sigqueue` |
| [STM32 에어 마우스](https://github.com/genius1998/air-mouse) | 보드를 기울이면 PC 커서가 움직이는 마우스, 펌웨어 + Win32 프로그램 | `STM32` `I2C` `UART` `Win32` |
| [Verilog 디지털 제어 시스템](https://genius1998.github.io/embedded_portfolio/#others/verilog-mode-select) | 키패드 스캔, FND 다중화, 클록 분주, 모드별 출력 선택을 Verilog로 설계 | `Verilog` `FPGA` |

전체 목록과 자세한 과정은 **[포트폴리오 사이트](https://genius1998.github.io/embedded_portfolio/)** 에 있습니다.

## 🏆 Awards · Certificate · Education

| 기간 | 내용 |
|---|---|
| 2026.07 – | SSAFY 16기 임베디드 트랙 (2027.06 수료 예정) |
| 2026.09 | 정보처리기사 |
| 2025.11 | 한국정보기술학회 대학생 논문경진대회 우수논문상 동상 (공동저자) |
| 2025.09 | 국립금오공과대학교 2025 프로그래밍 경진대회 3등 |
| 2025.06 | 한국정보기술학회 하계종합학술대회 논문 발표 (제1저자) |
| 2024.07 – 11 | 웹킷(Webkit)640 풀스택 개발자 양성과정 (마이크로디그리) |
| 2024.07 | AVR 기반 임베디드 펌웨어 설계 (IDEC 아카데미) |

## 🧠 Problem Solving

[![Solved.ac Profile](http://mazassumnida.wtf/api/v2/generate_badge?boj=effort98)](https://solved.ac/effort98)

<details>
<summary>이전 웹·백엔드 작업</summary>

- AI 광고성 콘텐츠 필터링 커뮤니티
- Spring Boot 기반 JWT 인증/커뮤니티 서비스
- FastAPI 추론 서버 연동 프로젝트

</details>
