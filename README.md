# 👋 Hi there! I'm Gwang Hyeon Kim (김광현)

**AI Convergence Robot Software Developer | Embedded Systems Engineer**

하드웨어의 뼈대부터 인공지능의 시각까지, 신뢰할 수 있는 로봇 시스템을 만듭니다. 
추상화 라이브러리에 의존하기보다 레지스터(Bare-metal)를 직접 제어하며 근본적인 원리를 탐구하고, 
Python 기반의 AI 비전 기술을 결합하여 실세계와 상호작용하는 지능형 임베디드 제어 시스템을 구축하는 것에 매력을 느낍니다.

📫 **Contact**: kimkcj2007@gmail.com
📄 **Portfolio**: [Notion 이력서 및 포트폴리오 보러가기](여기에 노션 링크 넣기)

---

### 🛠️ Tech Stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
</p>

**Embedded & Robotics**
<p>
  <img src="https://img.shields.io/badge/STM32 (Bare--metal)-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white"/>
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white"/>
  <img src="https://img.shields.io/badge/ROS2-22314E?style=flat-square&logo=ros&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
</p>

**AI & Vision**
<p>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLO11-00FFFF?style=flat-square&logo=yolo&logoColor=black"/>
  <img src="https://img.shields.io/badge/MediaPipe-00B2A9?style=flat-square"/>
  <img src="https://img.shields.io/badge/Hailo--8 NPU-111111?style=flat-square"/>
</p>

---

### 🚀 Key Projects

#### 1. 온디바이스 엣지 AI 기반 실시간 행동 분석 및 대응 방범 로봇
> 엣지 환경에서 NPU를 활용해 이상 행동을 실시간 분석하고 물리적으로 개입하는 로봇 시스템
* **Tech**: STM32F407, Raspberry Pi 5, Hailo-8 NPU, YOLO11s, MediaPipe
* **Roles & Features**:
  * 비전 처리(Pi 5)와 실시간 하드웨어 구동(STM32)을 분리한 상/하위 제어기 통합 아키텍처 구축
  * 멀티프로세싱 기반 AI 융합 추론 파이프라인 최적화 (지연시간 18.8ms, 29.68 FPS 확보)
  * I2C 간섭 방지를 위한 8-Bit 커스텀 병렬 통신 및 타이머 인터럽트 기반 비동기 시청각 대응 모듈 구현
* 🔗 [상세 코드 및 문서 보기](레포지토리 링크 넣기) | 🎥 [시연 영상](유튜브 링크 넣기)

#### 2. ROS2 기반 지능형 협업 폭발물 해체 로봇
> 자율 탐색 및 LeRobot 모방학습(Imitation Learning) 기반 매니퓰레이터 자율 조작 시스템
* **Tech**: ROS2, LeRobot, Nav2, SLAM, YOLOv11m, OpenCR, OpenMANIPULATOR-X
* **Roles & Features**:
  * ROS2 액션 서버 기반의 비동기 추론 환경을 구축하여 메인 스레드 블로킹 없는 제어 시스템 설계
  * PC 추론 서버와 엣지 디바이스 간 독립 무선 통신망(WLAN) 구축으로 레이턴시 5~10ms 최적화
  * 모듈 간 환경 충돌 해결을 위한 핵심 구동 모듈 독립 패키징 및 ROS2 상태 머신(State Machine) 통합
* 🔗 [상세 코드 및 문서 보기](레포지토리 링크 넣기) | 🎥 [시연 영상](유튜브 링크 넣기)

#### 3. 이륜 밸런싱 로봇 (Inverted Pendulum)
> 불규칙한 환경에서도 안정적으로 동적 평형을 유지하는 강건한(Robust) 밸런싱 제어 로봇
* **Tech**: STM32F411, MPU6050, PID Control, I2C/SPI
* **Roles & Features**:
  * 센서 퓨전(IMU + 엔코더) 및 위치/속도 결합형 PID 제어 알고리즘 구현 (1.5cm 요철 등반 안정성 확보)
  * Bare-metal 환경에서 I2C 하드웨어 타이밍(Fast Mode) 레지스터 제어로 통신 프리징 완벽 해결
  * 하드웨어 타이머 인터럽트 기반 비동기 시스템으로 밸런싱 루프 지연 없이 블루투스 및 도트 매트릭스 제어
* 🔗 [상세 코드 및 문서 보기](레포지토리 링크 넣기) | 🎥 [시연 영상](유튜브 링크 넣기)

#### 4. 다익스트라 적용 자율주행 서빙 로봇
> 다익스트라(Dijkstra) 알고리즘을 MCU 환경에 구현한 다중 목적지 최단 경로 주행 로봇
* **Tech**: STM32F407, C, IR/초음파 센서, UART
* **Roles & Features**:
  * 모터 제어 회로 설계부터 STM32 기반 펌웨어(GPIO, PWM, ADC 등) 전체 제어 아키텍처 1인 개발
  * 관성 오차 해결을 위한 PWM 가변 감속 프로파일 적용 (정지 오차 ±0.47cm 내외 달성)
* 🔗 [상세 코드 및 문서 보기](레포지토리 링크 넣기) | 🎥 [시연 영상](유튜브 링크 넣기)
