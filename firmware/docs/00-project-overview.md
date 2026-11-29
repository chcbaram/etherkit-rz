# 00. 프로젝트 개요

> 무엇을 만들고, 각 구성요소를 왜 그렇게 골랐는지. 단계별 상세는 [README.md](README.md) 의 로드맵에 있다.
> 관련: [11-vendor-libs.md](11-vendor-libs.md)
>
> 출처: EtherKit 회로도 V1.2 (`hardware/EtherKit_Board_Schematic.pdf`) · 이전 분석 자료 `etherkit-block-diagram.html` (저장소 밖) · RZ/N2L User's Manual: Hardware Rev.1.30 (저장소 밖)

![시스템 구성](images/system-overview.svg)

---

## 1. 목표

| # | 목표 | 끝났다고 보는 기준 |
|---|---|---|
| 1 | **보드 브링업** | LED · UART 콘솔 · CLI · 클럭 400 MHz · xSPI 플래시 부팅 · HyperRAM · FreeRTOS |
| 2 | **EtherCAT 슬레이브** | SOES 가 내장 ESC 위에서 돈다. PC 의 SOEM 에서 INIT → PREOP → SAFEOP → OP 로 가고 PDO 가 오간다 |
| 3 | **PC GUI 마스터 `baram-ecat`** | TwinCAT 의 I/O 화면 같은 **일반 EtherCAT 도구**. 스캔하면 왼쪽 트리에 슬레이브가 나오고, 고르면 오른쪽에 상세(정보 · 상태 · PDO · 실시간 값 · CoE · 업데이트)가 나와 값을 보고 설정한다. EtherKit 이 아닌 슬레이브도 같은 화면으로 다룬다. Windows · Linux · macOS 에서 같은 코드로 돈다 ([90](90-baram-ecat-ui.md)) |
| 4 | **부트로더 + 앱** | 부트로더가 TAG 를 검증하고 앱으로 점프한다. 업데이트는 **UART · USB · EtherCAT(FoE)** 세 경로로 한다 |

## 2. 시스템 구성

| 쪽 | 구성 |
|---|---|
| 보드 | `rzn2l-boot` (부트로더) → `rzn2l-fw` (앱: FreeRTOS · SOES · CLI). 내장 ESC 가 ETHCAT0~2 포트(RTL8211F)로 나간다. CN8 은 USB-UART 콘솔, CN7 은 USB HS 디바이스 |
| PC | `baram-ecat` (Rust · egui) → SOEM (C, 정적 링크) → 일반 이더넷 NIC (USB-Ethernet 어댑터 포함). 콘솔은 baram-term 으로 따로 본다 |
| 디버그 | J-Link → J1 (JTAG/SWD) → JLinkGDBServer → VSCode Cortex-Debug |

EtherCAT 은 IP 를 쓰지 않는다. PC 의 NIC 하나를 EtherCAT 전용으로 쓰고, raw 이더넷 프레임(EtherType `0x88A4`)이 그 NIC 를 지나간다.

## 3. 구성요소 선택

| 영역 | 선택 | 근거 |
|---|---|---|
| 빌드 | arm-none-eabi-gcc 15.3 + CMake + Ninja. `.sh` / `.bat` 는 만들지 않는다 | titan-mini · FRDM-IMXRT1186 과 같다. 이 PC 에 15.3 이 설치돼 있다 |
| FSP | **renesas/rz-fsp v4.3.0** 에서 필요한 파일만 커밋 고정으로 가져온다. 설정 · 생성물은 직접 쓴다 | e² studio 와 Smart Configurator 를 없애기 위해서다. 상세는 [11](11-vendor-libs.md) |
| 디버그 · 기록 | **J-Link** + JLinkGDBServer. 처음(20~24)에는 **RAM 실행**으로 플래시를 건드리지 않는다 | Renesas 공식 도구도 RZ 는 J-Link 만 지원한다. OpenOCD 와 probe-rs 는 RZ/N2L 에서 검증된 사례가 없다(블록도 분석 자료) |
| 플래시 기록 | 1순위 J-Link 플래시 로더. 안 되면 RAM 에 올린 우리 펌웨어의 CLI 로 xSPI 에 쓴다 | J-Link 가 GD25LQ64E(1.8 V)를 지원하는지는 확인하지 못했다 |
| RTOS | FreeRTOS (FSP `rm_freertos_port`, Cortex-R52) | 참조 보드와 같은 thread · module · event 구조를 쓴다 |
| 슬레이브 스택 | **SOES**. 내장 ESC 용 하드웨어 계층(`esc_hw.c`)을 **직접 쓴다** | 업스트림에 RZ 포트가 없다. 다만 ESC 가 온칩 버스에 메모리 맵으로 붙어 있어서, SPI 로 붙는 LAN9252 포트보다 단순하다. FSP 의 `rm_ethercat_ssc_port` 는 Beckhoff SSC(비공개 소스)를 전제로 해서 쓰지 않는다 |
| 마스터 스택 | **SOEM** v2.x 소스를 고정해 두고 `cc` 크레이트로 빌드해 정적 링크한다. 쓰는 함수만 FFI 로 감싼다 | 쓰는 API 가 작다(초기화 · 구성 · 상태 전이 · processdata · SDO · FoE). v2 의 컨텍스트 기반 `ecx_*` API 는 FFI 로 감싸기 좋다. **macOS 에서 Linux 와 같이 동작하는 것을 확인했다** (2026-11-29) |
| GUI | **Rust + egui (eframe)**, 레트로 테마 고정 | 이전에 만든 Rust/egui 레트로 테마 도구의 구조를 따른다. 검정 배경 · 고정폭 글꼴 · 1px 테두리 · 반전 선택으로 baram-term 과 같은 느낌을 낸다 |
| 업데이트 | 부트로더가 UART · USB CDC · **EtherCAT FoE** 를 받는다. TAG 는 `firm_tag_t` 를 쓴다 | EtherCAT 의 표준 업데이트 경로는 BOOT(Bootstrap) 상태의 FoE 다. TAG 와 `download.py` 는 FRDM-IMXRT1186 42~43장을 따른다 |

### 왜 Rust 인가

처음 목표는 "Rust 가 되면 Rust" 였다. 한때 Python(baram-term 의 retro-ui + pysoem)을 검토했지만 Rust 로 정했다.

| 걱정했던 것 | 실제 |
|---|---|
| 레트로 UI 를 새로 만들어야 한다 | egui 기본 위젯에 테마만 입히면 된다. 이전 Rust/egui 도구에서 테마 파일이 100줄이 안 됐다 |
| 세 OS 배포 | 같은 도구에서 macOS 유니버설 앱 · Windows(콘솔 창 없음) · Linux 묶음을 이미 만들어 봤다 |
| SOEM 을 Rust 에서 쓰기 | C 소스를 `cc` 로 빌드해 정적 링크한다. 쓰는 함수가 적어 FFI 를 직접 쓴다. macOS 동작은 확인했다 |

Rust 가 더 나은 점은 이렇다.

- **주기 루프가 흔들리지 않는다.** PDO 를 1 ms 단위로 주고받는 전용 스레드를 GC · GIL 없이 돌린다. DC 동기(54)까지 가면 차이가 난다.
- **실행 파일 하나로 배포한다.** Python 설치와 패키지 관리가 필요 없다.
- **작업 스레드 ↔ 화면 구조**(`mpsc`), 텍스트 진행바, 로그 창, 상태 줄, 개발용 스크린샷 환경변수를 이전 도구에서 그대로 가져온다. FoE 업데이트 화면(64)은 플래시 도구 화면과 거의 같다.

알아 둘 점이 둘 있다.

- egui 내장 글꼴에는 한글이 없다. **화면 문구는 영문**으로 하거나, 한글 글꼴을 실행 파일에 넣는다. 60에서 정한다.
- SOEM 을 정적 링크하므로 배포하는 실행 파일은 GPL-3.0 조건을 따른다([11](11-vendor-libs.md) 7절).

순수 Rust 마스터(ethercrab)는 SOEM 이 어떤 OS 에서 막힐 때만 대안으로 본다.

## 4. 저장소 구조

```
hardware/                 회로도 (ref/ 는 저장소 밖)
tools/                    개발 환경 스크립트 — setup_tools.py (gcc · cmake · ninja · J-Link · python · Rust 툴체인 점검)
firmware/
  docs/                   이 문서들
  rzn2l-fw/               앱
  rzn2l-boot/             부트로더 (40~)
software/
  baram-ecat/             PC GUI EtherCAT 마스터 (60~)
```

- `software/` 에는 **사용자가 실행하는 PC 프로그램**만 둔다. `tools/` 에는 **개발 환경 스크립트**만 둔다. 펌웨어 빌드 보조 스크립트(`fetch_rz_fsp.py`, `check_layers.py`)는 각 펌웨어 프로젝트의 `tools/` 에 둔다.
- 펌웨어 `src/` 는 단일 코어라서 `rt1180-boot` 처럼 평평하게 둔다. 계층 규약은 그대로다.

```
rzn2l-fw/src/
  main.c  main.h
  ap/        ap.c · modules/          애플리케이션 — 벤더 HAL 금지
  bsp/       bsp.c · ldscript/ · rtos/ MCU 초기화, 클럭, 시간
  hw/        hw.c · hw_def.h · driver/  MCU 의존을 가두는 층
  common/    def.h · err_code.h · core/ · hw/include/   포터블 — 벤더 HAL 금지
  lib/       rz_fsp/ · rz_cfg/ · cmsis/ · freertos/ · soes/
```

- 초기화 순서는 `main → bsp → hw → ap` 이고 기능은 `_USE_HW_*` 스위치로 켠다.
- `check_layers.py` 가 `ap/` 와 `common/` 에서 `R_*` · `FSP_*` · `BSP_*` 심볼과 FSP 헤더를 찾는다. titan-mini 12장 규칙과 같다.

## 5. 마일스톤

![로드맵](images/roadmap.svg)

| 마일스톤 | 로드맵 | 끝나면 되는 것 |
|---|---|---|
| **M0** 문서 | 00 · 11 · README | 이 문서 |
| **M1** 브링업 | 01~03 · 10 · 12 · 13 · 20~24 | J-Link 로 RAM 에 올려 LED · UART · CLI · 400 MHz |
| **M2** 단독 부팅 | 25~29 | 전원만 넣으면 xSPI 플래시에서 부팅. HyperRAM · FreeRTOS · event · EEPROM |
| **M3** 슬레이브 | 05 · 50~53 | PC 의 SOEM `slaveinfo` 에서 슬레이브가 보이고 OP 까지 간다. PDO 로 LED · 버튼 · DI/DO |
| **M4** GUI 마스터 | 60~63 | `baram-ecat` 으로 스캔 · 상태 전이 · PDO 그래프 · SDO |
| **M5** 업데이트 | 30 · 40~45 · 55 · 64 | 부트로더 + 세 경로 업데이트. GUI 에서 FoE 로 펌웨어를 올린다 |
| **M6** 다듬기 | 54 · 56 · 65 | DC 동기, EoE(선택), 세 OS 배포 |

## 6. 위험 요소

| 위험 | 영향 | 먼저 확인하는 곳 |
|---|---|---|
| J-Link 로 Cortex-R52 를 RAM 실행 디버그할 수 있는지 (macOS) | 막히면 M1 전체가 늦어진다 | 10 · 20 |
| rz-fsp BSP 가 GCC 로 바로 빌드되는지 | 필요한 파일은 다 있다(2026-11-29 확인). 링커 스크립트와 CMSIS 6 · FreeRTOS-Kernel 본체만 따로 둔다 | 20 ([11](11-vendor-libs.md) 4절) |
| FSP 생성물(설정 헤더 · `hal_data` · 벡터 테이블)을 손으로 쓰는 양 | 모듈이 늘 때마다 손이 간다 | 11 · 20 |
| SII EEPROM 이 ESC 의 I2C 핀에 붙어 있는지 | ESC 는 EEPROM 에뮬레이션을 지원하지 않는다. EEPROM 없이는 슬레이브가 안 뜬다 | 03 · 51 |
| SOEM 을 `cc` 로 세 OS 에서 빌드 | Windows 는 Npcap SDK 링크가 필요하다. macOS 동작은 확인했다 | 60 (첫 시험) |
| 칩 품번 M04 / M08 | 메모리 크기와 SVD 가 달라질 수 있다 | 03 (보드 실물) |
| OTP 의 디버그 인증(AUTHMODE)과 SCI/USB 부트 금지(SUDIS) 상태 | 디버거 접속이나 SCI 부트가 막힐 수 있다 | 10 · 20 |

## 7. 하지 않는 것

| 항목 | 이유 |
|---|---|
| 보안 부트 · OTP 쓰기 | 되돌릴 수 없다 |
| TSN · DLR · PRP · 이더넷 스위치 기능 | 상대 장비가 없어 검증할 수 없다 |
| e² studio · Smart Configurator · RT-Thread | 외부 도구 의존을 없애는 것이 목표다. 제조사 BSP 는 설정값을 대조하는 데만 쓴다 |
| Beckhoff SSC | 비공개 소스다. 오픈소스인 SOES 를 쓴다 |

## 8. 확인 필요

- [ ] 칩 품번 (M04 / M08)
- [ ] J-Link 소프트웨어의 RZ/N2L 장치 이름과 macOS 에서의 R52 접속
- [ ] J-Link 플래시 로더의 GD25LQ64E 지원
- [x] macOS 에서 SOEM 이 Linux 와 같이 동작하는지 — 확인했다 (2026-11-29). 권한은 프로그램을 `sudo` 로 실행하거나, NIC 가 쓰는 BPF 장치(`/dev/bpf*`)의 권한을 여는 명령으로 풀었던 것으로 기억한다. 정확한 명령 · SOEM 버전 · 빌드 방법은 60에서 다시 확인해 적는다
- [ ] Windows 에서 Npcap 으로 SOEM 빌드 · 동작
