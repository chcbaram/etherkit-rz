# etherkit-rz

RT-Thread **EtherKit** 보드(Renesas RZ/N2L — Cortex-R52 400 MHz, EtherCAT ESC 내장, 3포트 기가비트)의 베어메탈 펌웨어와 PC 용 EtherCAT 마스터.

보드에는 오픈소스 슬레이브 스택 **SOES** 를 올린다. PC 에서는 **SOEM** 기반의 레트로 GUI 마스터 **baram-ecat** 으로 슬레이브를 찾고 데이터를 주고받는다. 제조사 IDE(e² studio)와 설정 도구(Smart Configurator) 없이 **gcc + CMake + Ninja + J-Link** 만으로 빌드하고, 기록하고, 디버그한다.

| | |
|---|---|
| MCU | R9A07G084M08GBG (회로도 표기. README 는 M04, 실물 확인 필요) — Cortex-R52 400 MHz · TCM 256 KB · SRAM 1.5 MB |
| 부트 플래시 | GD25LQ64E 8 MB QSPI 1.8 V (xSPI0 CS0) · HyperRAM W958D8NBYA (xSPI0 CS1) |
| EtherCAT | 내장 ESC 3포트 + RTL8211F ×3 · SII EEPROM AT24C16 |
| 디버거 | J-Link (J1, 2×10 JTAG/SWD) |
| 콘솔 | UART0 → CH340N → CN8 USB-C |
| 툴체인 | Arm GNU Toolchain 15.3 · CMake · Ninja |
| SDK | renesas/rz-fsp v4.3.0 에서 필요한 파일만 (커밋 고정, BSD-3). 생성물은 직접 작성 |
| 스택 | 슬레이브 SOES · 마스터 SOEM (pysoem) · FreeRTOS |
| 상태 | **계획 단계** — 개요와 로드맵 문서만 있음 |

## 구성

```
hardware/              회로도 (ref/ 는 저장소 밖: HW 매뉴얼, 데이터시트)
tools/                 개발 환경 스크립트 (새 PC 점검)        — 예정
firmware/
  docs/                개발 문서 — 여기부터 읽는다
  rzn2l-fw/            앱 펌웨어                             — 예정
  rzn2l-boot/          부트로더 (UART · USB · EtherCAT FoE 업데이트) — 예정
software/
  baram-ecat/          PC GUI EtherCAT 마스터 (Python · retro-ui · pysoem) — 예정
```

## 문서

[firmware/docs/README.md](firmware/docs/README.md) 에서 시작한다. 현재 상태, 로드맵, 목차가 있다.

| 문서 | 내용 |
|---|---|
| [00-project-overview](firmware/docs/00-project-overview.md) | 목표, 시스템 구성, 구성요소 선택과 근거, 마일스톤, 위험 |
| [11-vendor-libs](firmware/docs/11-vendor-libs.md) | 제조사 FSP 와 외부 오픈소스를 이 저장소에서 관리하는 방식 |

## 검사

```bash
python3 firmware/docs/check_svg.py
python3 firmware/docs/check_links.py
```
