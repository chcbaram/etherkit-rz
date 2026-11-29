# 01. 부팅 시퀀스

> 리셋에서 `main()` 까지. 부트 모드 핀, 부트 ROM 이 하는 일, 로더 파라미터, 로더 프로그램, SCI · USB 부팅을 정리한다.
> 관련: [02-memory-map.md](02-memory-map.md) · [10-dev-environment.md](10-dev-environment.md) · [11-vendor-libs.md](11-vendor-libs.md)
>
> 출처: RZ/N2L User's Manual: Hardware **Rev.1.40** (R01UH0955EJ0140, 2026-03-31) 2장 · 3장 · 4장 — 아래에서 "HW 매뉴얼" · EtherKit 회로도 V1.2 7 · 12쪽 · rz-fsp v4.3.0 `bsp_loader_param.c` · `startup_core.c` · FSP xSPI0 부팅 링커 스크립트(제조사 BSP 의 생성물, 참고만)

![부팅 시퀀스](images/boot-sequence.svg)

---

## 0. 요약

| 단계 | 누가 | 어디서 | 하는 일 |
|---|---|---|---|
| ① 리셋 해제 | 하드웨어 | — | MD0~MD2 · MDV0~MDV4 · MDD 핀을 래치한다 |
| ② 부트 ROM | 칩 | `0x1100_0000` (64 KB) | 부트 모드대로 xSPI0 을 열고, 플래시 `0x6000_0000` 의 **로더 파라미터**를 읽어 체크섬을 본다 |
| ③ 로더 복사 | 부트 ROM | 플래시 → **BTCM** | **로더 프로그램**(최대 120 KB)을 BTCM `0x0010_2000~` 으로 복사하고 그 주소로 뛴다 |
| ④ 로더 | 사용자 코드 | BTCM | 앱을 플래시에서 RAM 으로 옮기고 앱으로 넘어간다 |
| ⑤ 앱 | 사용자 코드 | System RAM · ATCM | `main()` |

**④ 가 우리 부트로더 자리다.** 부트 ROM 이 처음부터 "외부 플래시 → TCM 으로 복사 → 실행" 하는 구조라, 부트로더를 TCM 에서 돌리는 FRDM-IMXRT1186 의 설계(40장)와 그대로 맞는다.

## 1. 부트 모드 — MD2 · MD1 · MD0

리셋 해제 순간(소프트웨어 리셋 제외)의 핀 레벨로 정한다(HW 매뉴얼 표 3.1).

| MD2 | MD1 | MD0 | 부트 모드 | EtherKit |
|---|---|---|---|---|
| L | L | L | **xSPI0 부팅 (x1 시리얼 플래시)** | **기본.** GD25LQ64E (xSPI0 CS0) |
| L | L | H | xSPI0 부팅 (x8, HyperFlash 등) | 해당 없음 |
| L | H | L | 16비트 버스 부팅 (NOR) | 해당 없음 |
| L | H | H | 시리얼 호스트 인터페이스 부팅 | 해당 없음 |
| H | L | L | 패럴렐 호스트 인터페이스 부팅 | 해당 없음 |
| H | L | H | **SCI (UART) 부팅** — SCI0 | 복구용 (CN8, 8절) |
| H | H | L | **USB 부팅** — USB HS 함수 (CDC) | 복구용 (CN7, 8절) |
| H | H | H | xSPI1 부팅 (x1) | 해당 없음 |

EtherKit 은 225핀 FBGA 라 여덟 모드가 모두 있다(121핀은 일부 없음).

### EtherKit 의 SW1

회로도 12쪽 "BOOT SWITCH". MD0 · MD1 · MD2 · MDD 네 선이 각각 **10 kΩ 으로 VCC_3V3 에 풀업**되어 있고, SW1(DIP 4) 의 반대쪽은 **GND** 다. 그래서 **스위치 ON = Low, OFF = High** 다.

| 쓰임 | MD0 | MD1 | MD2 | MDD |
|---|---|---|---|---|
| **xSPI0 부팅 (평소)** | ON | ON | ON | ON |
| SCI 부팅 | OFF | ON | OFF | ON |
| USB 부팅 | ON | OFF | OFF | ON |

- 위 표의 열 순서는 회로도의 배선 순서다(MD0 · MD1 · MD2 · MDD). **보드 실크의 1~4번과 맞는지는 실물로 확인한다.**
- MD 핀은 **리셋 해제 순간에만** 읽힌다. 스위치를 바꾼 뒤에는 리셋(SW2) 해야 한다.

### MDD — JTAG 해시 인증

| MDD | 동작 |
|---|---|
| Low | 일반 모드. JTAG 해시 인증 꺼짐 |
| High | JTAG 해시 인증 모드 (보안 기능이 있는 제품에서) |

**MDD 는 ON(Low) 으로 둔다.** 디버거 접속에 영향을 준다([10](10-dev-environment.md) 4절).

### MDV — I/O 전압 영역

MDV0~MDV4 는 이더넷 · xSPI I/O 영역의 전압(Low = 1.8 V, High = 3.3 V)을 정한다(HW 매뉴얼 표 3.2 · 3.3). EtherKit 회로도 7쪽 주석은 이렇다.

| 핀 | 영역 | EtherKit |
|---|---|---|
| MDV0 | ETH0 | 1.8 V |
| MDV1 | ETH1 | 1.8 V |
| MDV2 | ETH2 | 1.8 V |
| MDV3 | **xSPI0** | **1.8 V** — GD25LQ64E · HyperRAM 이 1.8 V 부품이라 맞다 |
| MDV4 | xSPI1 | 3.3 V |

MDV 핀은 ESC LED · ETHSW 핀과 겸용이다(P20_1~P20_4, P19_0). **MDV 설정과 실제 VCC1833_n 전원이 다르면 칩이 손상될 수 있다**(3.5.13.1). 보드 설계가 정한 것이므로 펌웨어가 건드릴 것은 없다. 다만 이 핀들을 ESC LED 로 쓸 때(51) 출력 레벨과 전압 영역이 맞는지 본다.

### 실행 중에 확인하기 — MD_MON

래치된 값은 `MD_MON` 레지스터(SYSC_NS `0x8028_0000` + `0x1100`)에 남는다(3.4.1). 21번 CLI 의 `hwinfo boot` 가 이것을 읽어 보여 준다.

| 비트 | 이름 | 뜻 |
|---|---|---|
| 0 | MDDMON | MDD |
| 8 | MDP | 패키지 (0 = 225 FBGA) |
| 12 · 13 · 14 | MD0MON · MD1MON · MD2MON | 부트 모드 |
| 16~20 | MDV0MON~MDV4MON | I/O 전압 |

## 2. 부트 ROM 이 하는 일

HW 매뉴얼 3.5.1 의 다섯 단계다. CPU0 에서 돈다.

1. 부트 모드에 맞춰 xSPI(또는 BSC)를 설정한다.
2. 외부 메모리에서 **로더 파라미터**를 읽고 `CHECK_SUM` 을 확인한다.
3. 로더 파라미터 값으로 xSPI 를 빠르게 다시 설정한다.
4. **로더 프로그램**을 외부 메모리에서 읽는다.
5. TCM 에 풀어 놓은 로더 프로그램의 시작 주소로 뛴다.

### xSPI0 x1 부팅의 초기 조건 (3.5.4.3)

로더 파라미터를 읽기 전까지는 아래 값으로 동작한다. **어떤 시리얼 플래시든 읽을 수 있는 가장 보수적인 설정**이다.

| 항목 | 값 |
|---|---|
| CPU 클럭 | 200 MHz |
| xSPI 클럭 | 12.5 MHz (로더 파라미터 `ACCESS_SPEED` 로 바꿀 수 있다) |
| 명령 | Read `0x03`, 주소 3바이트, 더미 0 |
| 프로토콜 | 1S-1S-1S |
| 플래시 리셋 | 소프트웨어 (`0x66` + `0x99`) |

> ### 함정 — 플래시를 1S-1S-1S 가 아닌 상태로 두면 다음 부팅이 실패할 수 있다
>
> 부트 ROM 은 `0x66 + 0x99` 소프트웨어 리셋을 보내고 1S-1S-1S 로 읽는다. 그런데 플래시가 QPI(4S-4S-4S) 같은 모드에 들어가 있으면 이 리셋 명령 자체를 못 알아들을 수 있다. HW 매뉴얼 3.5.13.3 은 이 경우 **플래시 하드웨어 리셋이 필요하다**고 적는다.
>
> 25번 xSPI 드라이버의 규칙으로 삼는다. **빠른 읽기는 1S-1S-4S / 1S-4S-4S 처럼 명령을 1비트로 보내는 방식만 쓴다.** QPI 로 바꾸지 않는다. GD25LQ64E 의 리셋 핀 결선은 03장에서 확인한다.

### 부트 ROM 이 끝난 뒤 남는 설정 (표 3.8)

로더 파라미터의 `xSPI_FLG` 가 `0x2236_0679` 면 xSPI 를 초기값으로 되돌리고, 아니면 부팅 때 설정을 그대로 남긴다. 남겨 두면 로더 · 앱이 xSPI 를 다시 열지 않고도 플래시를 메모리처럼 읽을 수 있다. 어느 쪽을 쓸지는 40장에서 정한다.

## 3. 로더 파라미터

플래시 맨 앞(`0x6000_0000`)의 **76바이트(0x4C)** 다(HW 매뉴얼 그림 3.2 · 표 3.7).

| 오프셋 | 이름 | 내용 |
|---|---|---|
| `0x00` | `CACHE_FLG` | `1` 이면 부팅 중 I1 · D1 캐시를 켠다 |
| `0x04` | `WRAPCFG_V` | xSPI WRAPCFG (DS 시프트). bit 13 이 1 일 때만 적용 |
| `0x08` | `COMCFG_V` | xSPI COMCFG |
| `0x0C` | `BMCFG_V` | xSPI BMCFG (PREEN 비트만) |
| `0x10` | `xSPI_FLG` | `0x2236_0679` = 부팅 뒤 xSPI 를 초기값으로 되돌림 |
| `0x14` | `LDR_ADDR_NML` | 로더 프로그램이 플래시의 어디 있는지 |
| `0x18` | `LDR_SIZE_NML` | 로더 프로그램 크기. **512 B 의 배수, 최대 120 KB** |
| `0x1C` | `DEST_ADDR_NML` | 로더를 풀어 놓을 BTCM 주소. **`0x0010_2000~0x0011_FFFF` 안** |
| `0x20` · `0x24` | — | 쓰지 않음 |
| `0x28` | `CSSCTL_V` | xSPI CS0 크기 |
| `0x2C` | `LIOCFGCS0_V` | xSPI CS0 링크 I/O 설정 (상위 16비트). bit 14 가 1 일 때만 적용 |
| `0x30~0x40` | — | 쓰지 않음 |
| `0x44` | `ACCESS_SPEED` | xSPI 클럭 (SCKCR 의 FSELXSPI0 · DIVSELXSPI0). 예: 800 MHz 기준 `100b` → 50 MHz |
| `0x48` | `CHECK_SUM` | `0x00~0x44` 의 32비트 값들을 **상위 16비트와 하위 16비트로 나눠 모두 더한 값** |

### FSP 가 만들어 준다

rz-fsp 의 `bsp/mcu/rzn2l/bsp_loader_param.c` 가 `g_bsp_loader_param[19]` 를 `.loader_param` 섹션에 둔다. 값은 `bsp_cfg.h` 의 설정 매크로에서 오고, `BSP_CFG_RAM_EXECUTION == 0 && BSP_CFG_USE_LOADER_PARAMETER == 1` 일 때만 만든다([11](11-vendor-libs.md) 4절).

- 링커 스크립트가 `.loader_param` 을 플래시 `0x6000_0000` 에 둔다.
- `LDR_ADDR_NML` · `LDR_SIZE_NML` · `DEST_ADDR_NML` 은 링커 심볼에서 온다.
- `CHECK_SUM` 계산이 맞는지는 25번에서 빌드 산출물을 직접 덤프해 확인한다. 틀리면 부트 ROM 이 아무것도 실행하지 않는다.

## 4. 로더 프로그램

부트 ROM 이 BTCM 으로 복사해 실행하는 사용자 프로그램이다(3.5.3).

| 조건 | 값 |
|---|---|
| 크기 | 512 B 의 배수, **최대 120 KB** |
| 플래시 위치 (xSPI0) | `0x6000_004C ~ 0x60FF_FE00` |
| 실행 위치 | BTCM `0x0010_2000 ~ 0x0011_FFFF` (BTCM 앞 8 KB 는 쓰지 않는다) |

HW 매뉴얼은 "ATCM 은 사용자 앱을 두는 자리로 가정한다" 고 적는다(그림 3.2 주 4).

### FSP 의 기본 구조 — 2단 부팅

FSP 의 xSPI0 부팅 링커 스크립트(제조사 BSP 의 생성물을 대조용으로 읽음)는 이렇게 짠다.

| 구간 | 플래시 | 실행 위치 | 내용 |
|---|---|---|---|
| 로더 파라미터 | `0x6000_0000` | — | `.loader_param` |
| 로더 | `0x6000_004C~` | **BTCM `0x0010_2000`** | startup · 시스템 초기화 · 앱 복사 (`.loader_text`, `.warm_start`) |
| 앱 | 로더 뒤 | **System RAM `0x1000_0000`** | 벡터 · `.text` · `.data` — 로더가 복사 |

startup 이 요구하는 링커 심볼(`_fvector_start`, `_text_start`, `__bss_start__` …)은 [11](11-vendor-libs.md) 4절에 있다.

### 우리 구조

| 단계 | 로더 자리(BTCM)에 오는 것 | 앱 |
|---|---|---|
| 20~24 | 없음. J-Link 가 앱을 RAM 에 직접 올린다(RAM 실행) | System RAM · ATCM |
| 25 | **FSP 기본 로더** — 플래시 부팅을 먼저 확인한다 | 로더가 복사 |
| 40~ | **우리 부트로더 `rzn2l-boot`** — TAG 검증, 업데이트, 앱 복사 | 부트로더가 복사 |

이렇게 하면 앱의 링크 배치는 세 단계에서 같다. 달라지는 것은 **누가 앱을 RAM 에 올리느냐**(J-Link · FSP 로더 · 우리 부트로더)뿐이다.

## 5. 리셋 직후 코어 상태

| 항목 | 값 | 출처 |
|---|---|---|
| 코어 | Cortex-R52 하나 (CPU0) | HW 매뉴얼 표 2.2 |
| 부트 ROM 이 끝난 뒤 벡터 테이블 기준 주소 | `0x0000_0000` (ATCM) | 표 2.2 |
| 예외 레벨 | Cortex-R52 는 **EL2** 로 리셋된다. rz-fsp `startup_core.c` 도 EL2 에서 시작해 `HVBAR` · MPU · TCM 을 잡고 `ELR_hyp` 로 EL1 으로 내려간다 | Arm Cortex-R52 TRM, rz-fsp |
| 부트 ROM 이 넘겨줄 때의 예외 레벨 | **EL2 로 추정.** startup 이 EL2 를 전제하기 때문이다 | 확인 필요 (20) |
| 글로벌 시스템 카운터 | 메인 OSC 25 MHz. Generic Timer 를 쓰려면 `CNTFID0 = 0x017D_7840` 을 써야 한다 | 2.5.1 |
| 주의 | **CPU 리셋 중에는 TCM 에 접근하지 않는다** — 교착된다 | 2.5.3 |

## 6. 부트 ROM 이 TCM 에 남기는 것과 디버거

- 부트 ROM 은 xSPI 플래시가 비어 있거나 체크섬이 틀리면 로더를 실행하지 않는다. 그때 코어가 어디서 멈추는지는 매뉴얼에 없다. **RAM 실행 디버그를 xSPI0 부팅 모드에서 할지, SCI 부팅 모드에서 할지**는 처음 접속할 때 정한다([10](10-dev-environment.md) 5절).
- SCI 부팅 모드에서는 부트 ROM 이 UART 에서 S-레코드를 기다리며 멈춰 있다(8절). 플래시를 읽지 않으므로 디버거가 붙기 좋은 상태로 보인다.

## 7. 부팅에 쓰이는 핀

| 부트 모드 | 핀 |
|---|---|
| xSPI0 x1 | XSPI0_CKP · XSPI0_CS0# · XSPI0_IO0 · XSPI0_IO1 |
| SCI | TXD0 · RXD0 (P16_5 · P16_6 → CH340N → CN8) |
| USB | USB_DP · USB_DM (CN7) |

포트 번호와 핀 기능 레지스터 값은 HW 매뉴얼 16.6.4 와 03장에서 정리한다.

## 8. SCI · USB 부팅 — 디버거 없이 BTCM 에 프로그램 올리기

플래시가 망가졌을 때 쓰는 **복구 경로**다. 부트 ROM 이 PC 에서 **Motorola S-레코드**(S0 · S3 · S7 만)를 받아 BTCM 에 쓰고 실행한다(3.5.7~3.5.11).

| | SCI 부팅 | USB 부팅 |
|---|---|---|
| 연결 | CN8 (CH340N → SCI0) | CN7 (USB HS, CDC) |
| 통신 | 115200 8N1 | USB CDC. PC 가 먼저 S0 `"OPEN"` 을 보낸다 |
| 시작 메시지 | `SCI Download mode (Normal SCI boot)` | `USB Download mode (Normal USB boot)` |
| 순서 | S0 `"HDR NM"` → `--- Load Program to BTCM ---` → S3 데이터 … → S7 시작 주소 `0x0010_xxxx` → `--- Start Boot Program on BTCM ---` | 같다 |
| 한도 | S3 레코드 3525개, BTCM 범위 안 | 같다 |

쓸모는 두 가지다.

- **플래시 복구.** 부트로더(`rzn2l-boot`)를 S-레코드로 만들어 SCI · USB 부팅으로 BTCM 에 올리면, 그 부트로더가 UART · USB 로 플래시를 다시 쓴다. 디버거도, Renesas 도구도 필요 없다. 이 과정을 `tools/` 의 파이썬 스크립트로 만들지는 43 · 44 에서 정한다.
- **디버거 없는 첫 실행.** J-Link 접속이 막힐 때의 비상 경로다.

> OTP 의 **SUDIS** 를 설정하면 SCI · USB 부팅이 영구히 막힌다(3.5.12). EtherKit 보드의 OTP 상태는 모른다. SW1 을 SCI 부팅으로 두고 CN8 에 시작 메시지가 나오는지로 확인할 수 있다.

## 9. 확인 필요

- [ ] SW1 실크 1~4번과 MD0 · MD1 · MD2 · MDD 의 대응 (보드)
- [ ] xSPI0 부팅 모드에서 플래시가 비었을 때 J-Link 가 붙는지 (10 · 20)
- [ ] 부트 ROM 이 로더로 넘어갈 때의 예외 레벨 (20)
- [ ] SCI 부팅 시작 메시지가 CN8 에 나오는지 → SUDIS 상태 (20 전후)
- [ ] FSP `bsp_loader_param.c` 의 `CHECK_SUM` 이 매뉴얼 규칙과 같은지 (25)
- [ ] GD25LQ64E 의 리셋 핀 결선 (03 · 25)
- [ ] xSPI0 x1 부팅에서 `ACCESS_SPEED` 를 얼마까지 올려도 되는지 (25)
