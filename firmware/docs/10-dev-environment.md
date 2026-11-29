# 10. 개발 환경

> 제조사 IDE(e² studio)와 설정 도구 없이 **gcc + CMake + Ninja + J-Link** 만으로 빌드, 적재, 디버그한다. 무엇을 왜 골랐는지와 보드에 붙이는 방법을 정리한다. OS 별 설치 절차는 `13-os-setup.md`(예정)에 둔다.
> 관련: [00-project-overview.md](00-project-overview.md) · [11-vendor-libs.md](11-vendor-libs.md)
>
> 출처: SEGGER KB [Renesas RZ/N2L](https://kb.segger.com/Renesas_RZ/N2L) (2026-09-16 수정본) · [J-Link 릴리스 노트](https://www.segger.com/downloads/jlink/ReleaseNotes_JLink.html) · [J-Link 모델 개요](https://www.segger.com/products/debug-probes/j-link/models/model-overview/) · EtherKit 회로도 V1.2 · 블록도 분석 자료 (저장소 밖) · rz-fsp v4.3.0 `bsp_loader_param.c`

---

## 0. 결론

| 도구 | 이 PC (2026-11-29) | 최소 | 역할 |
|---|---|---|---|
| Arm GNU Toolchain (`arm-none-eabi-gcc`) | 15.3.Rel1 | 13.2 (확인 필요) | 컴파일러. Cortex-R52 는 `-mcpu=cortex-r52` |
| CMake | 4.4.3 | 3.20 | 빌드 구성 |
| Ninja | 1.13.2 | 1.10 | 빌드 실행 |
| Python | 3.9.6 | 3.8 | 보조 스크립트 (표준 라이브러리만) |
| **SEGGER J-Link Software Pack** | **V9.98** (Homebrew `segger-jlink`) | V7.70a (RZ/N2L 지원 추가) | **적재 + 디버그 서버** (`JLinkExe`, `JLinkGDBServer`) |
| VSCode + `marus25.cortex-debug` + `ms-vscode.cpptools` | 둘 다 설치됨 | — | 편집 · 디버그 |
| Rust 툴체인 (`cargo`) | 설치 안 됨 | — | baram-ecat 용. 60번에서 |

설치하지 않는 것: e² studio, RZ Smart Configurator, Renesas Flash Programmer, OpenOCD, probe-rs, pyOCD.

새 PC 에서 처음 할 일은 하나가 될 것이다.

```bash
python3 tools/setup_tools.py        # 도구 버전 점검 + J-Link 확인 + SVD 준비 (예정)
```

## 1. 디버그 프로브를 고른 과정

titan-mini 는 pyOCD, FRDM-IMXRT1186 은 probe-rs 를 썼다. 둘 다 이 칩에는 쓸 수 없다. **RZ/N2L 의 CPU 는 Cortex-R52(ARMv8-R)** 이기 때문이다.

| 도구 | Cortex-R52 · RZ/N2L | 판단 |
|---|---|---|
| **J-Link** | SEGGER KB 에 RZ/N2L 페이지가 있다. Renesas 공식 도구도 RZ 는 J-Link 만 지원한다 | **채택** |
| probe-rs | ARMv8-R 코어 타입이 없다. `armv8a` 구현이 AArch32 를 다루고 2025년 Cortex-R52+ 관련 수정이 들어갔지만 RZ/N2L 타깃 정의와 사례가 없다 | 보류 |
| OpenOCD | 개발판에 `armv8r` 타깃이 있다(0.12.0 정식판에는 없음). RZ/N2L 설정 파일이 없고, 이 타깃은 플래시 알고리즘을 돌리지 못한다 | 보류 |
| pyOCD | Cortex-M 전용 | 불가 |

> J-Link 가 아닌 CMSIS-DAP 프로브(HSLink Pro 등)를 J1 에 꽂을 때는 주의한다. 이 프로브들은 14 · 16 · 18 · 20번 핀을 UART 신호로 쓰는데, EtherKit 의 J1 에서는 이 핀들이 **GND** 다. 출력끼리 단락될 수 있다(블록도 분석 자료).

## 2. J-Link 하드웨어

| 항목 | 내용 |
|---|---|
| 커넥터 | 보드 **J1** — 2×10, 2.54 mm IDC. J-Link 표준 20핀 배치와 같다 |
| VTref (1번) | 보드 VCC_3V3 에 연결. J-Link 가 신호 레벨을 3.3 V 로 맞춘다 |
| 신호 | 3 nTRST · 5 TDI · 7 TMS/SWDIO · 9 TCK/SWCLK · 13 TDO · 15 nRST |
| 리셋 | J1 15번 nRST 와 3번 nTRST 는 Power_PG1 과 AND 게이트를 거쳐 MCU 로 간다 |
| 모델 | 사용자 매뉴얼은 J-Link V11/V12 를 전제로 한다. 릴리스 노트 V9.44 의 Cortex-R52 수정 대상에 EDU Mini V1/V2 와 EDU/BASE/PLUS V12/V13 이 함께 나온다. 다만 **EDU Mini 가 Cortex-R 을 지원한다는 명시는 찾지 못했다** |

쓸 J-Link 모델과 펌웨어 버전은 처음 접속할 때 이 표에 적는다.

## 3. J-Link 소프트웨어

- macOS 는 Apple Silicon 용과 Universal 설치본이 있다. Windows · Linux 도 같은 Software Pack 이 있다.
- **장치 이름은 `R9A07G084M08GBG`** 다. V9.98 라이브러리(`libjlinkarm.9.98.0.dylib`)에 `R9A07G084M04` · `M04GBA` · `M04GBG` · `M08` · `M08GBA` · `M08GBG` 이 들어 있다. 이 장치를 고르면 J-Link 는 xSPI0(`0x6000_0000`) · xSPI1(`0x6800_0000`) 플래시 뱅크를 함께 등록한다.
- 설치본의 릴리스 노트(`Doc/ReleaseNotes/ReleaseNotes.html`)에 RZ/N2L 항목이 있다.

| 버전 | 내용 |
|---|---|
| V7.70a | **RZ/N2L 디버그 · 플래시 기록 지원 추가** |
| (이후) | 병렬 CFI NOR 기록, 백그라운드 접근(RTT), 트레이스 버퍼, 리셋 후 접속 · 부팅 뒤 인증 수정 |
| V9.30 | RZ/T2M · RZ/N2L **xSPI 플래시 로더** 오류 처리 추가 — xSPI 플래시 로더가 있다는 뜻이다 |

그 밖에 웹 릴리스 노트에서 본 관련 항목은 아래와 같다.

| 버전 | 날짜 | 내용 |
|---|---|---|
| V9.44 | 2026-05-20 | Cortex-R52: USR 모드(AArch32)로 도는 코어 디버깅 수정 |
| V9.70 | 2026-08-19 | RZ/T2H · RZ/N2H 보조 코어 리셋 (N2L 아님) |
| V9.94 | 2026-11-11 | RZ/T2N 디버그 · 플래시 기록 추가 (N2L 아님) |

### 처음 접속해 본 결과 (2026-11-29)

| 항목 | 결과 |
|---|---|
| 프로브 | J-Link **하드웨어 V9.40**, 펌웨어 `J-Link V9 compiled May 7 2021`, S/N 59406510. V9.98 로 접속해도 펌웨어 업데이트를 제안하지 않았다 |
| VTref | **3.33 V** — 보드 전원 정상 |
| JTAG 체인 | 장치 1개, `0x6BA00477` CoreSight JTAG-DP, IRLen 4 |
| 디버그 인증 | **필요 없음** — `Authenticated device detected. Skipping authentication process. OCDREG_STATUS: 0x00000001` |
| AP · 코어 | AP0 APB-AP · AP1 APB-AP · AP2 AXI-AP. Cortex-R52 디버그 `0x8041_0000`, CTI `0x8042_0000`. 브레이크포인트 8 · 워치포인트 8, EL0~EL2 AArch32, FPU 단 · 배정밀도 |
| **결과** | **접속 실패** — 위 정보를 다 읽은 직후 `Could not connect to the target device` (`JLINK_Connect` 반환 `0xFFFFFEFA`). JTAG · SWD, 4 MHz · 1 MHz, GDB 서버 `-nohalt -noir` 모두 같다 |

원인은 아직 모른다. 의심하는 순서는 이렇다.

1. **보드 상태.** 지금 플래시에 있는 공장 펌웨어가 돌거나 부트 ROM 이 어딘가에 머물러 있을 수 있다. SW1 을 **SCI 부팅**(부트 ROM 이 UART 대기)으로 바꾸고 다시 붙여 본다([01](01-boot-sequence.md) 1 · 8절).
2. **프로브.** V9 하드웨어와 2021년 펌웨어가 ARMv8-R 코어 접속을 끝까지 지원하는지 확인하지 못했다. Renesas 사용자 매뉴얼은 J-Link V11/V12 를 전제한다. 1번으로도 안 되면 V11 이상 프로브로 시험한다.

## 4. 접속 절차 — SEGGER KB 가 요구하는 것

SEGGER KB 의 RZ/N2L 리셋 절차는 세 단계다.

1. 리셋 직후 코어가 바로 멈추도록 **`EDECR.RCE = 1`** 을 설정한다.
2. 리셋 핀을 토글한다.
3. 필요하면 **디버그 인증**을 통과한다.

### 디버그 인증

RZ/N2L 은 OTP 의 인증 모드(AUTHMODE)에 따라 접속 전에 128비트 ID 를 요구할 수 있다(HW 매뉴얼 9장). SEGGER KB 는 접속 전에 이런 명령을 넣는 예를 든다.

```
exec SetCPUConnectIDCODE 67452301EFCDAB8966442200CCBBAA88
```

이 값은 KB 의 예시다. **EtherKit 보드의 OTP 상태는 모른다.** 출하 상태라면 인증이 없을 가능성이 크지만, 처음 접속할 때 확인한다. 이 명령은 쓰지 않아도 되면 쓰지 않는다.

### 핀 조건

| 핀 | 조건 | EtherKit |
|---|---|---|
| BSCANP | Low 여야 디버그 TAP 이 선택된다 | 회로도 6쪽에서 GND. 할 일 없음 |
| MDD | 보안 제품에서는 올바른 상태여야 한다(KB). Low 면 해시 기반 JTAG 인증이 꺼진다 | SW1 DIP 에 있다. **Low 로 둔다** (확인 필요: 스위치 방향) |
| MD0~MD2 | 부트 모드 | SW1 DIP. 5절 참고 |

HW 매뉴얼은 부팅 중에는 디버거의 리셋 요청을 금지한다(9.4.3절). 그래서 디버거는 `reset halt` 대신 **nRST 핀으로 리셋한 뒤 부트 ROM 이 끝나면 멈추는** 방식이 맞다. J-Link 의 RZ/N2L 리셋 처리가 이것을 해 주는지 처음 접속할 때 본다.

## 5. RAM 실행으로 시작한다

20~24번은 프로그램을 **RAM(ATCM 또는 시스템 SRAM)에 올려 실행**한다. 플래시를 건드리지 않으므로, J-Link 접속 문제와 플래시 기록 문제가 섞이지 않는다.

| 항목 | 방법 |
|---|---|
| 빌드 | rz-fsp 설정 `BSP_CFG_RAM_EXECUTION = 1`. 이때 `bsp_loader_param.c` 는 로더 파라미터를 만들지 않는다([11](11-vendor-libs.md) 4절) |
| 링크 | 코드 · 데이터를 ATCM · SRAM 에 둔다. 주소는 02장에서 확정한다 |
| 적재 | `JLinkGDBServer` → `arm-none-eabi-gdb` 의 `load` 로 ELF 를 RAM 에 쓴다. PC 는 ELF 진입점(startup 의 리셋 핸들러)으로 둔다 |
| 실행 | 리셋 후 부트 ROM 이 끝난 상태에서 적재하고 `continue` 한다. 이후 전원을 끄면 프로그램이 사라진다 |

**리셋 핸들러는 EL2 에서 시작해 EL1 으로 넘어간다**(rz-fsp `startup_core.c`). GDB 로 PC 를 직접 옮길 때 코어가 EL2 상태인지 확인해야 한다. 부트 ROM 이 끝난 뒤의 예외 레벨은 HW 매뉴얼로 확인한다.

### RAM 디버그 중 부트 모드 — 확인 필요

부트 ROM 이 플래시에 무엇을 하는지에 따라 디버그가 흔들릴 수 있다. 두 경우를 시험해 본다.

| 부트 모드 (SW1) | 예상 |
|---|---|
| xSPI0 부팅 (MD 모두 Low) — 기본 | 플래시가 비어 있거나 깨져 있으면 부트 ROM 이 어디서 멈추는지 모른다. 그 상태에서 J-Link 가 붙는지 본다 |
| SCI 부팅 (MD2=High, MD1=Low, MD0=High) | 부트 ROM 이 UART 로 프로그램을 기다리며 멈춰 있다. 플래시를 읽지 않으므로 RAM 디버그에 더 안정적일 수 있다 |

SW1 은 10 kΩ 풀업이라 스위치를 켜면 Low 가 되는 구조로 보인다. 보드에서 확인한다.

## 6. 플래시 기록 경로 (25번부터)

| 순위 | 경로 | 상태 |
|---|---|---|
| 1 | **J-Link 플래시 로더** (`JLinkExe loadfile`, GDB `load`) | SEGGER KB 는 **RZ/N2L-RSK** 보드 기준이다(Macronix QSPI, xSPI0 핀 맵 제시). EtherKit 의 **GD25LQ64E(1.8 V)** 를 지원하는지는 모른다 |
| 2 | **우리 펌웨어의 CLI** — RAM 에 올린 펌웨어가 xSPI0 에 쓴다 (`r_xspi_qspi`) | 25번에서 어차피 만드는 드라이버다. 디버거 종류와 무관하게 동작한다 |
| 3 | SCI 부팅 + Renesas Device Setup (R01AN6471) | 디버거 없이 USB-UART 로 쓴다. 미리 빌드된 프로그램은 RSK 용이라 그대로 될지 모른다. 비상용으로만 둔다 |

FRDM-IMXRT1186 에서 배운 것: 디버거의 플래시 알고리즘이 쓰는 설정과 부트 ROM 이 읽는 설정은 다를 수 있다. **기록 성공은 부팅 성공이 아니다.** 25번의 검증은 전원을 다시 넣은 뒤의 부팅으로 한다.

## 7. VSCode

`marus25.cortex-debug` 의 J-Link 서버 종류를 쓴다.

```jsonc
{
  "name": "Debug RAM (J-Link)",
  "type": "cortex-debug",
  "request": "launch",
  "servertype": "jlink",
  "device": "R9A07G084M08GBG",
  "interface": "jtag",              // SWD 도 되는지 처음 접속할 때 본다
  "executable": "${workspaceFolder}/build/rzn2l-fw.elf",
  "svdFile": "${workspaceFolder}/tools/R9A07G084M08.svd",
  "runToEntryPoint": "main"
}
```

- 실제 `launch.json` 은 20번에서 만든다. 호스트 절대경로는 넣지 않는다(titan-mini 12장 규칙). J-Link 경로는 Cortex-Debug 설정의 `armToolchainPath` · `JLinkGDBServerPath` 를 사용자 설정에 둔다.
- 적재는 CMake 의 `flash` 타깃으로도 한다. `.sh` / `.bat` 는 만들지 않는다. `tools/flash.cmake` 가 `JLinkExe` 명령 파일을 만들어 실행한다.

## 8. 저장소에 넣지 않는 것

| 자산 | 위치 | 받는 법 |
|---|---|---|
| J-Link Software Pack | OS 기본 설치 경로 | SEGGER 사이트 |
| SVD (`R9A07G084M08.svd`) | `firmware/rzn2l-fw/tools/` (`.gitignore`) | rz-fsp 저장소에는 없다. Renesas 의 RZ/N FSP 팩 안에 있다(블록도 분석 자료). 받는 방법은 `setup_tools.py` 를 만들 때 정한다 |
| RZ/N2L HW 매뉴얼 | `hardware/ref/` (`.gitignore`) | Renesas 사이트 |

## 9. 보드 연결

| 항목 | 설정 |
|---|---|
| 전원 | DC 잭 J5 (9~24 V) 또는 USB VBUS (CN7 · CN8) |
| 디버거 | J-Link → **J1** |
| 콘솔 | **CN8** USB-C → CH340N → UART0 (P16_5 TXD0 / P16_6 RXD0), 115200 8N1. macOS 에서는 `/dev/cu.usbserial-*` 또는 `/dev/cu.wchusbserial*` 로 보일 것이다 |
| 부트 모드 | **SW1** (MD0~MD2, MDD). 5절 |
| 리셋 | SW2 (RESET) |

## 10. 확인 필요 (처음 접속할 때)

- [x] J-Link Software Pack 설치 — V9.98
- [x] 장치 이름 — `R9A07G084M08GBG`
- [x] 디버그 인증 — 필요 없음 (OCDREG_STATUS 1)
- [ ] **코어 접속 실패의 원인** — SCI 부팅 모드에서 재시도, 안 되면 V11 이상 프로브
- [ ] 쓸 J-Link 모델과 Cortex-R52 지원 (지금 V9.40)
- [ ] JTAG / SWD 둘 다 되는지
- [ ] SW1 의 방향 — 켜면 Low 인지
- [ ] xSPI0 부팅 / SCI 부팅 중 어느 쪽에서 RAM 디버그가 안정적인지
- [ ] 부트 ROM 이 끝난 뒤 코어의 예외 레벨 (EL2 / EL1)
- [ ] J-Link 플래시 로더의 GD25LQ64E 지원 (25)
- [ ] 콘솔 장치 이름 (`/dev/cu.*`) — 지금 이 PC 에는 CH340 이 보이지 않는다
