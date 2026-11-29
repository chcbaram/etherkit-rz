# 11. 제조사 · 외부 라이브러리 관리

> RZ/N2L FSP 와 오픈소스 라이브러리를 이 저장소에서 어떻게 가져오고, 고정하고, 고치는지 정한다.
> **이 문서는 방침과 검토다.** rz-fsp v4.3.0 구성은 4절에서 확인했다. `tools/fetch_rz_fsp.py` 와 `SOURCES.md` 는 20번 단계에서 만든다.
> 관련: [00-project-overview.md](00-project-overview.md)
>
> 출처: [renesas/rz-fsp](https://github.com/renesas/rz-fsp) v4.3.0 README · LICENSE.md · 릴리스 노트, [renesas/rzn-fsp](https://github.com/renesas/rzn-fsp) README, [RT-Thread-Studio/sdk-bsp-rzn2l-etherkit](https://github.com/RT-Thread-Studio/sdk-bsp-rzn2l-etherkit), FRDM-IMXRT1186 `docs/11-sdk-vendoring.md`, titan-mini `docs/11-fsp-config.md`

---

## 1. 방침

1. **FSP 는 renesas/rz-fsp v4.3.0 을 쓴다.** 커밋 SHA 를 고정하고 필요한 파일만 가져와 저장소에 커밋한다. 평소 빌드에는 네트워크도 설치된 SDK 도 필요 없다.
2. **e² studio 와 Smart Configurator 를 쓰지 않는다.** 이 도구들이 만들던 설정 헤더 · `hal_data` · 핀 · 벡터 · 클럭 설정 · 링커 스크립트는 **우리가 직접 쓴다.**
3. **제조사 보드 자료(RT-Thread BSP)는 참고만 한다.** 코드도 생성물도 가져오지 않는다. 핀 · 클럭 · PHY 설정값을 대조하는 데만 쓴다.
4. **벤더 파일은 고치지 않는다.** 고쳐야 할 일이 생기면 우리 코드에서 감싸거나 덮어쓴다(FRDM 11장 5절과 같다).
5. 오픈소스(CMSIS · FreeRTOS · SOES)도 **같은 방식**으로 고정한다. 출처와 sha256 은 각 `SOURCES.md` 에 남긴다.

## 2. 참조 보드들과 비교

| 저장소 | SDK 위치 | 생성물 | 외부 도구 의존 |
|---|---|---|---|
| ti-am263 | 설치된 MCU+ SDK 11.0 경로 (`${COM_TI_MCU_PLUS_SDK_AM263X_INSTALL_DIR}`) | SysConfig 가 빌드할 때마다 `Debug/syscfg` 에 만든다. 커밋하지 않는다 | CCS · SysConfig · SDK 설치가 꼭 있어야 한다 |
| titan-mini | FSP 소스를 vendoring | RASC 생성물을 한 번 커밋한 뒤 손으로 고친다 | 구조를 바꿔 재생성할 때만 RASC |
| FRDM-IMXRT1186 | 커밋 고정 fetch + `SOURCES.md` | 없다. 링커와 부트 헤더를 직접 쓴다 | 없다 |
| **etherkit-rz** | **FRDM 방식** (rz-fsp v4.3.0 커밋 고정) | **직접 쓴다** (`src/lib/rz_cfg/`) | **없다** |

ti-am263 은 **피할 구조**의 예다. 클론만 해서는 빌드되지 않고, SDK 설치 경로와 IDE 버전에 묶인다.

titan-mini 와 다른 점도 있다. titan-mini 는 RASC 를 macOS 에서 돌릴 수 있어서 생성물을 **씨앗**으로 썼다. RZ 용 Smart Configurator 와 e² studio 는 Windows/Linux 전용이다(v4.3.0 배포물이 `.exe`). 그리고 생성기를 쓰지 않는 것이 이번 목표다. 그래서 생성물을 처음부터 우리 파일로 쓴다.

## 3. 어떤 FSP 를 쓰나

| 후보 | 상태 | 판단 |
|---|---|---|
| renesas/rzn-fsp v3.1.0 | 2026-02 개발 종료, 보관(archive) 처리 | 쓰지 않는다 |
| RT-Thread BSP 안의 FSP | 2.2.0 (`fsp_version.h`). 프로젝트마다 생성물이 같이 커밋돼 있다 | **대조용 참고만** |
| **renesas/rz-fsp v4.3.0** | 2026-11 릴리스. RZ/A · G · N · T · V 통합. BSD-3 | **쓴다** |

v4.3.0 릴리스 노트에 RZ/N2L 항목이 있다(기본 SVC 스택 0x400 → 0x1000). RZ/N2L 이 계속 관리되고 있다는 뜻이다.

### 저장소에서 가져올 곳

```
rz-fsp/
└── rzn/rz/
    ├── board/rzn2l_rsk/      참고만 (보드가 다르다)
    └── fsp/
        ├── inc/              api/ · instances/ · fsp_features.h · fsp_version.h
        └── src/              bsp/ · r_ioport/ · r_sci_uart/ · ...
```

모듈은 **쓰는 단계에서** 하나씩 가져온다. 전부 받아 두면 설정 헤더가 없는 모듈까지 빌드에 잡힌다(titan-mini 11장 7절).

| 단계 | FSP 모듈 |
|---|---|
| 20 LED | `bsp` · `r_ioport` |
| 21 UART | `r_sci_uart` |
| 23 swtimer | `r_cmt` (또는 Generic Timer, 22에서 정한다) |
| 25 xSPI 플래시 | `r_xspi_qspi` |
| 26 HyperRAM | `r_xspi_hyper` |
| 27 FreeRTOS | `rm_freertos_port` |
| 29 EEPROM | `r_iic_master` |
| 30 USB | `r_usb_basic` · `r_usb_pcdc` (TinyUSB 와 비교해 정한다) |
| 50 PHY | `r_ether_selector` · `r_ether_phy` (· `r_gmac` 은 MDIO 접근에 필요하면) |
| 51~ ESC | **FSP 모듈 없음.** SOES `esc_hw.c` 가 ESC 레지스터를 직접 다룬다. 클럭 · 리셋 · 핀은 `bsp` 와 `r_ether_selector` 로 |
| 54 DC | `r_gpt` 또는 ESC SYNC0 인터럽트 직접 |

## 4. v4.3.0 구성 확인 (2026-11-29)

v4.3.0 태그를 `rzn/` 만 받아(29 MB) 직접 확인했다.

| | |
|---|---|
| 태그 | `v4.3.0` = [`f4fd2e1`](https://github.com/renesas/rz-fsp/tree/f4fd2e11fdd44b863c2de16c34e0e1cdc489232c) (2026-11-03) |
| `fsp_version.h` | `4.3.0` |
| RZ/N 경로 | `rzn/rz/fsp/{inc,src}` · `rzn/rz/board/{rzn2l_rsk,rzn2h_evb}` |

### 있는 것

| 확인할 것 | 결과 | 위치 (`rzn/rz/fsp/src/bsp/` 기준) |
|---|---|---|
| 디바이스 헤더 | **있다** — `R9A07G084.h` 하나로 M04 · M08 공용 | `cmsis/Device/RENESAS/Include/` |
| startup · system | **있다** — GCC 경로 포함. EL2 에서 시작해 `ELR_hyp` 로 EL1 진입, BTCM · 주변장치 영역 설정 | `cmsis/Device/RENESAS/Source/{startup,system}.c`, `Source/cr/{startup,system}_core.c` |
| Cortex-R52 코어 헤더 | **있다** — `core_cr52.h`, `cmsis_cp15.h` | `cmsis/Device/RENESAS/Include/cr/` |
| 캐시 · MPU · IRQ (R 코어) | **있다** | `mcu/all/cr/bsp_{cache,mpu,irq,delay}_core.c` |
| RZ/N2L 전용 BSP | **있다** — `bsp_feature.h`, `bsp_mcu_info.h`, **`bsp_loader_param.c`** (플래시 부팅용 로더 파라미터) | `mcu/rzn2l/` |
| FreeRTOS Cortex-R52 포트 | **있다** — `port.c`, `portmacro_cr52.h` | `../rm_freertos_port/cr52/` |
| 3절에서 쓸 모듈 | **전부 있다** — `r_ioport` `r_sci_uart` `r_cmt` `r_xspi_qspi` `r_xspi_hyper` `r_iic_master` `r_usb_basic` `r_usb_pcdc` `r_ether_selector` `r_ether_phy` `r_gmac` `r_gpt` | `../` |

### 저장소 밖에서 가져와야 하는 것

| 무엇 | 왜 | 출처 |
|---|---|---|
| CMSIS 6 Core 의 `cmsis_gcc.h` · `cmsis_version.h` · `r-profile/cmsis_gcc_r.h` | `cmsis_compiler_rz.h` 가 GCC 에서 `cmsis_gcc.h` 를 include 한다. CMSIS 6 에는 R-profile GCC 헤더가 있다(로컬 RA 도구의 CMSIS 6.1.0 에서 확인) | [ARM-software/CMSIS_6](https://github.com/ARM-software/CMSIS_6) — 태그는 20에서 고정 |
| FreeRTOS-Kernel 본체 (`tasks.c` 등, `FreeRTOS.h`) | rz-fsp 에는 포트만 있다 | [FreeRTOS/FreeRTOS-Kernel](https://github.com/FreeRTOS/FreeRTOS-Kernel) — 27에서 고정 |
| 링커 스크립트 | rz-fsp 에 `.ld` 가 없다 | **직접 쓴다** (6절) |
| SVD | rz-fsp 에 없다 | FSP 팩. 저장소 밖 자산 (9절) |

### 링커 스크립트가 만들어 줘야 하는 심볼

startup · system 이 아래 심볼을 참조한다. 6절의 링커 스크립트는 이 이름들을 정의해야 한다.

```
_fvector_start  _fvector_end      _text_start   _text_end
_data_start     _data_end         __bss_start__ __bss_end__
_noncache_start _noncache_end     _sncbuffer_start _sncbuffer_end
_secondary_start _secondary_end   __exidx_start __exidx_end
__extab_start   __extab_end       __section_end
```

### 개발 순서에 주는 영향

- `bsp_loader_param.c` 는 `BSP_CFG_RAM_EXECUTION` 이 0 이고 `BSP_CFG_USE_LOADER_PARAMETER` 가 1 일 때만 로더 파라미터를 만든다. **20~24 의 RAM 실행 빌드와 25 의 플래시 부팅 빌드를 설정 스위치 하나로 가를 수 있다.** 로더 파라미터 형식을 직접 만들 필요가 없을 수도 있다(25에서 확인).
- `bsp_feature.h` 에 ATCM 0-wait 최대 클럭이 400 MHz(`BSP_FEATURE_CGC_CR52_ATCM_0WAIT_MAX_FREQ_HZ`)로 적혀 있다. 22번 클럭 설정에서 참고한다.
- 이 파일들이 실제로 GCC 15.3 으로 컴파일되는지는 아직 모른다. 20번에서 처음 빌드할 때 확인한다.

## 5. 직접 쓰는 생성물 — `src/lib/rz_cfg/`

Smart Configurator 가 만들던 파일을 직접 쓴다. 이 디렉터리는 **벤더 파일이 아니라 우리 파일**이다. 고쳐도 된다.

| 파일 | 내용 | 값의 출처 |
|---|---|---|
| `fsp_cfg/bsp/bsp_cfg.h` · `bsp_mcu_family_cfg.h` · `bsp_mcu_device_cfg.h` | 칩 · 패키지 · 스택 크기 · 캐시 · 부트 설정 | HW 매뉴얼, FSP `bsp` 의 `#ifndef` 기본값 |
| `fsp_cfg/r_<모듈>_cfg.h` | 모듈별 파라미터 체크 · 기능 스위치 | 모듈 헤더의 설정 매크로 |
| `fsp_gen/hal_data.c/h` | 모듈 인스턴스 (`g_uart0` 등) | 모듈 API 문서 |
| `fsp_gen/pin_data.c` | 핀 설정 표 | 회로도 V1.2 → [03](README.md#목차) (예정) |
| `fsp_gen/vector_data.c/h` | 인터럽트 이벤트 · 핸들러 | HW 매뉴얼 인터럽트 표 |
| `fsp_gen/bsp_clock_cfg.h` | PLL · 분주 (400 MHz) | HW 매뉴얼 클럭 장 |

- 모듈을 하나 추가할 때마다 **cfg · 인스턴스 · 벡터 세 곳**을 손댄다. 무엇을 왜 그렇게 넣었는지는 그 기능 문서(20~)에 남긴다.
- RT-Thread 의 같은 파일(FSP 2.2.0)은 **값 대조용**으로만 연다. 2.x 와 4.x 는 구조체와 매크로 이름이 다를 수 있다. 복사하면 차이가 조용히 숨는다.

## 6. 링커 스크립트와 startup

FRDM 과 같이 `bsp/ldscript/` 에 직접 쓴다. FSP 가 주는 링커 스크립트가 있더라도 참고만 한다.

| 영역 | 주소 | 쓰는 곳 |
|---|---|---|
| ATCM · BTCM | 확인 필요 (TCM 합계 256 KB) | 20~24 RAM 실행, 부트로더 |
| 시스템 SRAM | 확인 필요 (1.5 MB) | 데이터, RTOS 힙, ESC 버퍼 |
| xSPI0 CS0 (GD25LQ64E) | `0x6000_0000` | 25~ 플래시 부팅, 앱 |
| xSPI0 CS1 (HyperRAM) | 확인 필요 | 26~ |

플래시 부팅에는 이미지 앞에 **로더 파라미터**가 있어야 한다. 부트 ROM 이 이것을 읽어 프로그램을 RAM 으로 복사한다. 형식은 01장에서 HW 매뉴얼로 확정하고, 이미지 생성은 `tools/mkimage.py` (python3) 로 한다.

## 7. 외부 오픈소스

| 라이브러리 | 버전 | 위치 | 라이선스 | 비고 |
|---|---|---|---|---|
| rz-fsp | v4.3.0 | `src/lib/rz_fsp/` | BSD-3-Clause | Dave2D(Renesas Open License)는 가져오지 않는다 |
| CMSIS 6 | rz-fsp 가 고정한 커밋 | `src/lib/cmsis/` | Apache-2.0 | Core-R 만 |
| FreeRTOS-Kernel | rz-fsp 가 고정한 커밋 (`d877cd5`) | `src/lib/freertos/` | MIT | |
| SOES | 고정할 태그는 51에서 정한다 | `src/lib/soes/` | GPL-2.0 + 링크 예외 | 하드웨어 계층(`esc_hw.c`)은 우리 코드 |
| SOEM | v2.x (태그는 60에서 고정) | `software/baram-ecat/soem/` | GPL-3.0 또는 RT-Labs 상용 | **커밋 고정으로 vendoring** 하고 `cc` 크레이트로 빌드 · 정적 링크. FFI 는 직접 쓴다 |
| Rust 크레이트 (eframe/egui 등) | `Cargo.lock` 고정 | `software/baram-ecat/Cargo.toml` | 대부분 MIT/Apache-2.0 | crates.io 에서 받는다. `Cargo.lock` 을 커밋한다 |

### 라이선스 영향

- **펌웨어**: SOES 는 GPL-2.0 이지만 "링크되는 파일" 예외가 있다. 우리 펌웨어 코드는 이 저장소의 MIT 라이선스를 유지할 수 있다. SOES 파일 자체는 원래 라이선스 그대로 둔다.
- **baram-ecat**: SOEM(GPL-3.0)을 정적 링크하므로 **배포하는 실행 파일은 GPL-3.0 조건**을 따른다. baram-ecat 소스를 GPL-3.0 으로 내거나, 실행 파일을 배포하지 않고 소스로만 두는 것 중 하나를 65에서 정한다. 펌웨어(MIT)와는 별개다.

## 8. 가져오지 않는 것

| 항목 | 이유 |
|---|---|
| e² studio · Smart Configurator | 외부 도구 의존을 없앤다. Windows/Linux 전용이기도 하다 |
| RT-Thread 커널과 BSP 코드 | 참고만 한다 |
| `rm_ethercat_ssc_port` | Beckhoff SSC(비공개 소스)를 전제로 한다. SOES 를 쓴다 |
| renesas/rzn-fsp (2.x · 3.x) | 보관 처리되었다 |
| CherryECAT | RT-Thread BSP 의 EtherCAT 예제가 쓴다. 우리는 SOES/SOEM 으로 정했다 |

## 9. 저장소 밖 자산

`tools/setup_tools.py` 가 있는지 점검한다. 저장소에는 넣지 않는다.

| 자산 | 크기 | 위치 |
|---|---|---|
| RZ/N2L User's Manual: Hardware | 수십 MB | `hardware/ref/` (`.gitignore`) |
| SVD | — | 환경변수 또는 `tools/` (`.gitignore`) |
| J-Link 소프트웨어 | — | SEGGER 설치 (세 OS) |

## 10. 모듈을 추가할 때

1. `tools/fetch_rz_fsp.py` 의 파일 목록에 원본 경로를 더한다.
2. `python3 tools/fetch_rz_fsp.py` 를 실행한다. `SOURCES.md` 가 갱신된다.
3. `rz_cfg/fsp_cfg/r_<모듈>_cfg.h` 를 쓴다.
4. `rz_cfg/fsp_gen/hal_data.c/h` 에 인스턴스를, 인터럽트를 쓰면 `vector_data.c/h` 에 이벤트를 더한다.
5. CMake 의 FSP 소스 목록에 `.c` 를 더한다. **glob 하지 않는다.**
6. `fsp_xxx.h: No such file` 로 깨지면 그 헤더의 원본을 찾아 1번부터 다시 한다.

`python3 tools/fetch_rz_fsp.py --check` 는 받아 둔 파일이 고정한 커밋의 원본과 같은지 확인한다. 다른 PC 에서 같은 환경인지 볼 때 쓴다.

## 11. FSP 를 올릴 때

1. 새 태그의 SHA 로 바꾸고 `fetch_rz_fsp.py` 를 돌린다.
2. `git diff src/lib/rz_fsp` 로 바뀐 API 를 본다. 릴리스 노트의 RZ/N2L 항목을 읽는다.
3. `rz_cfg/` 의 설정 헤더를 새 기본값과 대조한다. 생성기가 없으므로 **이 단계가 사람 몫**이다.
4. 전 기능을 다시 시험한다. 결과를 이 문서의 버전 표에 남긴다.

## 12. 확인 필요

- [x] 4절 — rz-fsp v4.3.0 구성 (2026-11-29)
- [ ] rz-fsp BSP 가 GCC 15.3 으로 컴파일되는지 (20)
- [ ] CMSIS 6 · FreeRTOS-Kernel 고정 태그
- [ ] TCM · SRAM · HyperRAM 주소 (02장)
- [ ] SOES 최신 태그와 GPL 예외 문구의 정확한 범위
- [x] macOS 에서 SOEM 동작 — 확인했다 (2026-11-29)
- [ ] SOEM 고정 태그와, macOS 용 osal/oshw 를 어디서 가져오는지 (60)
