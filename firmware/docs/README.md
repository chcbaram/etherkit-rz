# EtherKit (RZ/N2L) 펌웨어 문서

RT-Thread EtherKit 보드(Renesas RZ/N2L — Cortex-R52 400 MHz, EtherCAT ESC 내장)의 브링업 기록과 계획. 보드에는 SOES 슬레이브를, PC 에는 SOEM 기반 GUI 마스터 `baram-ecat` 을 둔다. 제조사 IDE · 설정 도구 없이 gcc + CMake + Ninja + J-Link 만으로 진행한다.

## 현재 상태 (2026-11-29)

| | |
|---|---|
| 보드 | EtherKit (회로도 RT-EtherKit V1.2, 2024-12-23) · MCU `R9A07G084M08GBG` (회로도 표기, 실물 확인 필요) |
| 단계 | **M0 계획** — 개요([00](00-project-overview.md)), 라이브러리 관리([11](11-vendor-libs.md)), 이 로드맵 |
| 디버거 | J-Link (J1) — 아직 접속해 보지 않았다 |
| 콘솔 | UART0 (P16_5 TXD0 / P16_6 RXD0) → CH340N → CN8 — 예정 |
| SDK | renesas/rz-fsp v4.3.0 (`f4fd2e1`, 구성 확인 완료) · 생성물 직접 작성 |
| 펌웨어 | 없음 |
| PC | `software/baram-ecat` (Rust · egui · SOEM) — 없음 |

### 다음 작업

1. **J-Link 코어 접속** — 인증 없음 · JTAG 체인 · 코어 인식까지는 됐고 마지막 접속에서 실패한다. SW1 을 SCI 부팅으로 바꿔 재시도 ([10](10-dev-environment.md) 3절)
2. **03 보드 매핑** — 회로도 핀 매핑, 블록도를 저장소로
3. **20 LED** — RAM 실행으로 첫 점멸

### 미해결 과제

| 과제 | 왜 중요한가 | 언제 |
|---|---|---|
| 칩 품번 M04 / M08 | RT-Thread README 는 M04, 회로도와 사용자 매뉴얼은 M08 이다. 메모리와 SVD 가 달라질 수 있다 | 03 (보드 실물) |
| **보드 전원 고장 (2026-11-29)** | CN8 로 VCC_5V(5 V)는 들어오지만 PMIC(DA9080, IC22) 출력이 나오지 않아 D16 이 꺼져 있다. 처음에는 VTref 3.33 V 로 정상이었고, 보드 전원을 뺀 동안 J-Link 가 J1 에 꽂혀 있었다. 역급전 영향인지 고장인지 가리지 못했다. 회로도 9쪽 측정점: VSYS · EN · TP11(1.1 V) · TP10(1.8 V) · VCC_3V3 · TP14(PG1) | 보드 수리 · 교체 뒤 |
| J-Link 코어 접속 실패 | 프로브 V9.40 · 펌웨어 2021. 인증은 필요 없고 코어까지 인식한 뒤 실패한다. 보드 상태인지 프로브인지 가려야 한다. M1 전체의 전제다 | 지금 ([10](10-dev-environment.md) 3절) |
| J-Link 플래시 로더의 GD25LQ64E(1.8 V) 지원 | 안 되면 우리 CLI 로 xSPI 에 쓴다 | 25 |
| rz-fsp BSP 의 GCC 빌드 | v4.3.0 에 디바이스 헤더 · startup · CR52 코어 헤더 · FreeRTOS 포트는 있다(확인). CMSIS 6 의 `cmsis_gcc.h` 와 FreeRTOS-Kernel 본체, 링커 스크립트는 따로 둔다. GCC 15.3 으로 실제 컴파일되는지는 모른다 | 20 ([11](11-vendor-libs.md) 4절) |
| OTP 디버그 인증 · SUDIS | 디버거 접속이나 SCI 부트가 막힐 수 있다 | 10 |
| SII EEPROM 결선 | AT24C16(IIC0, P13_2/P13_3)이 ESC I2C 핀인지. ESC 는 EEPROM 에뮬레이션을 지원하지 않는다 | 03 · 51 |
| SOEM 을 Rust 에서 세 OS 로 빌드 | `cc` 크레이트로 정적 링크. macOS 에서 Linux 와 같이 동작하는 것은 확인했다(2026-11-29). Windows(Npcap)는 남았다 | 60 |

## 문서 번호 규칙

| 대역 | 성격 |
|---|---|
| `00` | 프로젝트 개요 |
| `01~09` | 하드웨어 · 부팅 레퍼런스. 원문(HW 매뉴얼, 회로도)에서 확인한 사실 |
| `10~19` | 개발 환경과 프로젝트 구조 |
| `20~29` | 기반 기능. 기능 하나당 문서 하나 — "무엇을 왜 + 막혔던 지점 + 검증 방법" |
| `30~39` | 주변장치 |
| `40~49` | 부트로더 · 업데이트 |
| `50~59` | EtherCAT 슬레이브 (PHY · ESC · SOES) |
| `60~69` | PC GUI 마스터 `baram-ecat` |
| `90~99` | 설계 메모 · TODO. 구현하면 해당 대역의 정식 문서로 옮긴다 |

확인하지 못한 것은 확인하지 못했다고 적는다. 각 문서 끝의 "확인 필요" 에 남긴다.

## 목차

### 개요 · 레퍼런스

| 문서 | 내용 | 상태 |
|---|---|---|
| [00-project-overview](00-project-overview.md) | 목표, 시스템 구성, 구성요소 선택과 근거, 마일스톤, 위험 | ✅ |
| [01-boot-sequence](01-boot-sequence.md) | 부트 모드(SW1: ON = Low), MDV 전압, 부트 ROM 다섯 단계, 로더 파라미터 76 B, 로더 ≤ 120 KB → BTCM, SCI · USB 부팅(복구) | ✅ |
| [02-memory-map](02-memory-map.md) | 주소 공간, TCM · System RAM · 미러 · AXIS 별칭, xSPI0 CS0/CS1, 주변장치 베이스, 배치와 플래시 파티션(초안) | ✅ |
| `03-board-mapping.md` | 회로도 V1.2 에서 확정한 핀 매핑과 부품 목록. 블록도 | 예정 |
| `05-ethercat-overview.md` | 내장 ESC, `ether_selector` 로 포트 나누기, RTL8211F ×3, SII EEPROM, LED | 예정 |

### 환경 · 구조

| 문서 | 내용 | 상태 |
|---|---|---|
| [10-dev-environment](10-dev-environment.md) | J-Link 를 고른 이유, 접속 절차(리셋 정지 · 디버그 인증), RAM 실행 전략, 플래시 기록 경로, VSCode | ✅ (조사 · 실물 확인 남음) |
| [11-vendor-libs](11-vendor-libs.md) | rz-fsp 와 오픈소스 관리 방식, 직접 쓰는 생성물, 라이선스 | ✅ (방침) |
| `12-project-skeleton.md` | 디렉터리, 계층 규칙, CMake, 링크, VSCode, `software/` 와 `tools/` 의 구분 | 예정 |
| `13-os-setup.md` | macOS / Windows / Linux 구축 절차 (펌웨어 + baram-ecat) | 예정 |

### 로드맵

| 번호 | 내용 | 마일스톤 | 상태 |
|---|---|---|---|
| 20 | **LED** — RGB LED(P14_3/P14_0/P14_1). J-Link 로 RAM 실행, 빌드 · 적재 · 검증 루프 | M1 | 예정 |
| 21 | **UART0 + CLI + 로그** — 부팅 배너, baram-term 으로 확인 | M1 | 예정 |
| 22 | **클럭** — 25 MHz 크리스털 → 400 MHz, 실측 | M1 | 예정 |
| 23 | **버튼 · swtimer** — KEY1 P14_2 · KEY2 P16_3 | M1 | 예정 |
| 24 | **reset** — 리셋 원인, `reset boot` 의 바탕 | M1 | 예정 |
| 25 | **xSPI 플래시 + 플래시 부팅** — GD25LQ64E 지우기/쓰기, 로더 파라미터, 전원만으로 부팅 | M2 | 예정 |
| 26 | **HyperRAM** — xSPI0 CS1, `psram test` | M2 | 예정 |
| 27 | **FreeRTOS** — thread · module | M2 | 예정 |
| 28 | **event** — 발행 · 구독, 버튼 스레드 | M2 | 예정 |
| 29 | **EEPROM** — AT24C16, SII 내용 읽기 | M2 | 예정 |
| 30 | **USB CDC** — CN7. FSP `r_usb_pcdc` 와 TinyUSB 중 정한다. 두 번째 CLI 채널, 부트로더의 전제 | M5 | 예정 |
| 31~ | CAN-FD · RS-485 · ADC · 절연 DI/DO | — | 나중 |
| 40 | **부트 구조 (설계)** — 부트로더 / 앱 분리, 파티션, TAG(`firm_tag_t`), 머무는 조건, 점프 | M5 | 예정 |
| 41 | **부트로더 골격** — `firmware/rzn2l-boot`, RTOS 없음 | M5 | 예정 |
| 42 | **TAG 검증과 점프** | M5 | 예정 |
| 43 | **UART 다운로드** — `download.py` (FRDM 43장과 같은 프로토콜) | M5 | 예정 |
| 44 | **USB 다운로드** — CDC 위에 같은 프로토콜 | M5 | 예정 |
| 45 | **EtherCAT FoE 업데이트** — 부트로더가 BOOT 상태에서 FoE 로 받는다 | M5 | 예정 |
| 50 | **MDIO · PHY** — RTL8211F ×3 링크, 공유 MDC/MDIO | M3 | 예정 |
| 51 | **ESC 기초** — 클럭 · 리셋 · 레지스터, SII EEPROM 로드, LED | M3 | 예정 |
| 52 | **SOES 포팅** — `esc_hw.c` 작성. PC 에서 SOEM `slaveinfo` 로 OP 까지 | M3 | 예정 |
| 53 | **PDO · CoE 객체 사전** — LED · 버튼 · DI/DO · ADC 매핑, ESI XML | M3 | 예정 |
| 54 | **DC · SYNC0** — 분산 클럭 동기 | M6 | 예정 |
| 55 | **FoE** — 앱에서 파일 받기. 45 의 전 단계 | M5 | 예정 |
| 56 | **EoE** (선택) | M6 | 예정 |
| 60 | **baram-ecat 뼈대 · SOEM 시험** — SOEM 을 `cc` 로 세 OS 에서 빌드하고 Rust 에서 `slaveinfo` 재현. 레트로 테마, 트리 · 상세 · 로그 · 상태 줄 배치 ([90](90-baram-ecat-ui.md)) | M4 | 예정 |
| 61 | **NIC 선택 · 스캔 · 장치 트리** — General · EtherCAT 탭 (식별자, 상태 전이, AL status) | M4 | 예정 |
| 62 | **주기 스레드 · Process Data · Online 탭** — PDO 매핑, 실시간 값, 출력 쓰기, 그래프 | M4 | 예정 |
| 63 | **CoE 탭** — 객체 사전 탐색(SDO Info), SDO 읽기 · 쓰기 | M4 | 예정 |
| 64 | **Update 탭** — FoE 펌웨어 업데이트, 45 와 짝 | M5 | 예정 |
| 65 | **세 OS 배포** — macOS 유니버설 앱 · BPF 권한(`sudo` 또는 `/dev/bpf*` 권한 열기), Windows Npcap, Linux raw socket 권한(`sudo` 또는 `CAP_NET_RAW`), GPL-3.0 정리 | M6 | 예정 |
| [90](90-baram-ecat-ui.md) | **baram-ecat 화면 설계 (메모)** — 트리 + 상세 탭 구조, 탭별 필요 상태, 스레드 구조. 60에서 정식 문서로 옮긴다 | M4 | 설계 메모 |

### 구현에서 제외한 것

이 보드와 PC 한 대로 검증할 수 없거나 되돌릴 수 없는 것은 하지 않는다.

- **보안 부트 · OTP 쓰기.** 되돌릴 수 없다.
- **TSN · DLR · PRP · 이더넷 스위치.** 상대 장비가 없다. 세 포트는 EtherCAT 에만 쓴다.

### 순서 근거

- **UART 가 먼저다(21).** 이후 모든 단계의 검증이 로그와 CLI 로 바뀐다.
- **RAM 실행으로 시작한다(20~24).** J-Link 접속과 플래시 기록이라는 두 위험을 떼어 놓는다. 플래시 부팅(25)은 기반 기능이 다 선 뒤에 한다.
- **클럭을 UART 다음에 둔다(22).** PLL 설정이 틀리면 칩이 멈춘다. 로그가 있어야 원인을 좁힌다.
- **FreeRTOS 를 EtherCAT 앞에 둔다(27).** SOES · USB · CLI 가 동시에 돌아야 한다. 나중에 넣으면 드라이버를 스레드 안전하게 다시 손봐야 한다.
- **슬레이브(50~53)를 GUI(60~)보다 먼저 한다.** SOEM 의 CLI 예제(`slaveinfo`, `simple_test`)로 먼저 확인하면, GUI 문제와 슬레이브 문제가 섞이지 않는다.
- **GUI 를 부트로더보다 먼저 한다(M4 → M5).** 사용자가 보는 목표(스캔 · 데이터 송수신)가 먼저 선다. GUI 의 FoE 화면(64)은 부트로더 FoE(45)와 함께 한다.
- **부트로더는 뒤에 둔다(40~).** USB(30)와 FoE(55)가 앱 안에서 먼저 검증되어야 한다. 부트로더가 생기면 메모리 배치가 고정되고 같은 드라이버를 두 프로젝트에서 관리해야 한다(titan-mini 의 근거와 같다).

## 그림

| 그림 | 문서 |
|---|---|
| ![](images/system-overview.svg) | [00](00-project-overview.md) 시스템 구성 |
| ![](images/roadmap.svg) | [00](00-project-overview.md) 마일스톤 |
| ![](images/boot-sequence.svg) | [01](01-boot-sequence.md) 부팅 시퀀스 |
| ![](images/memory-map.svg) | [02](02-memory-map.md) 메모리 맵 |
| ![](images/baram-ecat-layout.svg) | [90](90-baram-ecat-ui.md) baram-ecat 화면 구성 |

그림은 전부 손으로 쓴 SVG 다. 코드블록 ASCII 아트는 한글이 2칸 폭이라 정렬이 깨진다. 아래 두 스크립트로 검사한다.

```bash
python3 firmware/docs/check_svg.py      # 글자 겹침 · 박스 이탈
python3 firmware/docs/check_links.py    # 상대 링크 · 앵커
```

## 출처

| 자료 | 위치 |
|---|---|
| EtherKit 회로도 V1.2 | `hardware/EtherKit_Board_Schematic.pdf` |
| RZ/N2L Group User's Manual: Hardware Rev.1.40 (R01UH0955EJ0140) | `hardware/ref/` (저장소 밖, `.gitignore`) |
| RZ/N2L Datasheet Rev.1.40 (R01DS0397EJ0140) | `hardware/ref/` (저장소 밖) |
| EtherKit 블록도 분석 (2026-11) | `~/Downloads/etherkit-block-diagram.html` (저장소 밖. 03장에서 이 저장소로 옮긴다) |
| renesas/rz-fsp v4.3.0 | <https://github.com/renesas/rz-fsp> |
| RT-Thread EtherKit BSP (참고만) | <https://github.com/RT-Thread-Studio/sdk-bsp-rzn2l-etherkit> |
| SOES · SOEM | <https://github.com/OpenEtherCATsociety/SOES> · <https://github.com/OpenEtherCATsociety/SOEM> |
| egui / eframe | <https://github.com/emilk/egui> |

### 아직 없는 자료

- RZ/N2L Chip Errata
- GD25LQ64E · W958D8NBYA · RTL8211F 데이터시트
- EtherCAT ETG.1000 · ETG.2000 (ESI)
- R01AN6471 (RZ/T2 · RZ/N2 Device Setup, SCI 부트 백업 경로)

## 참조한 기존 프로젝트

| 저장소 | 가져올 것 |
|---|---|
| FRDM-IMXRT1186 | **라이브러리 관리**(커밋 고정 fetch + `SOURCES.md`), 문서 번호 대역, 부트로더 · TAG · `download.py`, 직접 쓰는 링커 스크립트 |
| titan-mini (RA8P1) | 계층 규칙과 `check_layers.py`, CMake 구성, FSP 모듈을 glob 하지 않는 규칙, Renesas FSP 를 다뤄 본 경험(`bsp_linker_info.h`, `fsp.ld` 함정) |
| ti-am263 (AM263, Cortex-R5F) | Cortex-R 경험(캐시 · MPU 를 켜는 자리), `common/hw/include` 의 넓은 공용 API 헤더 세트(cdc · loader · ymodem · nvs · eeprom · fault). **라이브러리 관리는 반례**다([11](11-vendor-libs.md) 2절) |
| baram-term | 레트로 화면의 겉모습과 조작감 (테마 · 단축키 · 로그 창) |
| 이전 Rust/egui 레트로 테마 도구 | **baram-ecat 의 뼈대** — egui 레트로 테마, 작업 스레드 ↔ 화면(`mpsc`), 텍스트 진행바, 개발용 스크린샷 환경변수, 세 OS 배포 스크립트 |

같은 기능의 구현본이 여럿이면 **파일의 마지막 커밋일이 가장 최근인 것**을 가져온다. 예를 들어 log.c 는 ti-am263(2026-02)보다 titan-mini · FRDM 판이 우선이다.
