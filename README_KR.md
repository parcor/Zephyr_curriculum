🌐 [English](./README.md) | [한국어](./README_KR.md)

# Zephyr RTOS 커리큘럼 개요

Zephyr RTOS의 API와 설계 철학을 순서대로 익히는 23개 랩 시리즈입니다. 각 랩은
독립된 `.md` 파일이며, 번호 순서대로 진행하면 개념이 서로 쌓이도록 구성돼
있습니다. 스레드 생성, 동기화/통신 도구, 타이밍 제어부터 ESP32-S3에서의
멀티코어·전력 관리, 마지막으로 커스텀 디바이스 드라이버 작성까지 다룹니다.

> ⚠️ **PlatformIO는 ESP32 칩용 Zephyr 프레임워크를 지원하지 않습니다.**
> `platformio.ini`에 `framework = zephyr`를 설정해도 espressif32 플랫폼에서는
> 빌드되지 않음이 PlatformIO 커뮤니티와 GitHub 이슈에서 확인됐습니다. 그래서
> 이 커리큘럼은 Zephyr 공식 도구인 **west**를 사용하고, VS Code는 에디터 +
> "Zephyr IDE" 확장을 통한 빌드/플래시 GUI로 활용합니다.

> 📄 **설치 중 에러가 발생했다면**: 아래 1~2단계는 "모든 게 순조롭게 될 때"의
> 흐름을 설명합니다. 실제로는 호스트 도구 누락, Python 버전 호환성, 권한
> 문제 등 여러 이슈를 만날 수 있는데, 이런 개별 에러들은 별도 문서인
> **`ZEPHYR_SETUP_TROUBLESHOOTING.md`**에서 다룹니다. 이 문서와 함께 열어두고
> 진행하세요.

## 사전 준비물

- PC (Windows / macOS / Linux; Windows는 WSL2 권장)
- Python 3, Git 설치
- ESP32-S3 보드 (데이터 전송을 지원하는 USB 케이블)
- 최소 5GB의 여유 디스크 공간 (Zephyr SDK + 모듈 소스 다운로드용)
- 인터넷 연결 (초기 설치 시 다운로드 용량이 크니 네트워크 상태를 먼저 확인할 것)

> 🚨 **Windows 사용자이고 계정명(사용자 폴더명, `C:\Users\???`)에 한글 등
> 비ASCII 문자가 포함돼 있다면 먼저 읽어보세요.** Python과 Zephyr SDK
> 툴체인은 기본적으로 사용자 폴더 아래(`C:\Users\<계정명>\...`)에 설치되는데,
> 이 경로에 비ASCII 문자가 있으면 실제로 `cmake.exe`가 크래시하는 것이
> 확인됐습니다(`STATUS_STACK_BUFFER_OVERRUN`, 종료 코드 `3221226505`).
> **계정명 자체를 바꿀 필요는 없고, Python과 SDK의 설치 위치만 ASCII 전용
> 경로로 지정하면 됩니다.** 아래 2단계의 방법 B가 처음부터 이렇게 구성돼
> 있습니다.

---

## 1단계. VS Code에 Zephyr IDE 확장 설치

1. VS Code 확장(`Ctrl+Shift+X`)에서 `Zephyr IDE` 검색
2. **mylonics**가 만든 **Zephyr IDE** 확장 설치
3. 설치 후 VS Code 재시작

---

## 2단계. west 환경 및 Zephyr SDK 설정

### 방법 A — Zephyr IDE 확장 사용 (GUI 기반)

> ⚠️ 실제로는 아래처럼 수동 개입이 필요한 지점을 여러 번 만나게 됩니다.
> "확장이 몇 번 클릭으로 다 해준다"는 기대보다는, 아래 단계를 하나씩 밟으며
> 확인해가는 게 좋습니다. 막히는 지점 대부분은
> `ZEPHYR_SETUP_TROUBLESHOOTING.md`에서 다룹니다.

1. **먼저 빈 폴더를 열어야 합니다.** Zephyr IDE 확장의 모든 명령은 "현재 VS
   Code에 열려 있는 폴더"를 기준으로 동작하므로, 폴더를 안 열고 명령을
   실행하면 `No workspace folder open. Please open a folder first.` 에러가
   납니다.
   - `File → Open Folder`로 새로 만든 **빈 폴더**를 엽니다
   - **비ASCII 문자나 공백이 없는 경로**를 권장합니다(예: `C:\zephyrproject`) -
     비ASCII 문자나 공백이 포함된 경로는 이후 west/CMake 빌드 과정에서 문제를
     일으킨 적이 있습니다

2. 왼쪽 Activity Bar의 **Zephyr IDE 아이콘**을 클릭합니다(확장의 공식
   이름은 "**IDE for Zephyr**"입니다. 설치 직후 아이콘이 안 보이면 VS Code를
   재시작하세요)

3. 명령 팔레트(`Ctrl+Shift+P`)에서 **`Zephyr IDE: Setup Standard
   Workspace`**를 실행합니다
   - ⚠️ 이름이 비슷한 명령이 여러 개 있습니다(`Setup West Environment`,
     `Setup Workspace from Git`, `Setup Workspace from Current/External
     Directory`, `Re-run West Setup`, `Skip West Setup` 등). 처음
     시작하는 거라면 반드시 **Setup Standard Workspace**를 선택하세요

4. **Host Tools 확인 화면**이 나타나며 필요한 도구 목록(Python3, Git, CMake,
   Ninja, DTC/Devicetree Compiler, gperf, wget 등)이 각각 Installed 또는
   Not Available로 표시됩니다
   - **Not Available로 표시된 항목은 계속 진행하기 전에 반드시 설치해야
     합니다** - 설치하지 않고 넘어가면 이후 단계에서 아무 에러 메시지 없이
     조용히 멈춰버릴 수 있습니다
   - Windows에서는 `winget`으로 한 번에 설치할 수 있습니다(먼저 PowerShell을
     **관리자 권한**으로 실행):
     ```powershell
     winget install Kitware.CMake Ninja-build.Ninja oss-winget.dtc oss-winget.gperf wget 7zip.7zip
     ```
   - 설치 후에는 PATH 변경사항이 반영되도록 **VS Code를 완전히 종료했다가
     다시 열어야** 합니다(창 새로고침만으로는 부족합니다)
   - 재시작 후 Host Tools 화면으로 돌아가 전부 Installed로 바뀌었는지
     확인합니다

5. Host Tools가 모두 통과하면 west workspace 생성 → Zephyr 소스 다운로드 →
   SDK 설치까지 자동으로 진행됩니다(네트워크 속도에 따라 몇 분에서 수십 분까지
   걸릴 수 있습니다)

6. ⚠️ **중요 - 자동 선택된 SDK/보드는 항상 확인할 것.** 자동 설정 과정이
   의도치 않은 기본 SDK를 선택하는 경우가 실제로 확인됐습니다(예: 공식
   `zephyr-sdk-x.y.z` 대신, ESP32-S3와 전혀 무관한 Cortex-M 기반 보드용
   샘플 SDK인 `SRSDK`(`sr110_cm55`)를 받아오는 경우). 이렇게 되면 이후
   `west boards`에 esp32s3 계열 보드가 아예 안 뜹니다.
   - 출력 패널("IDE for Zephyr" 채널)에서 다운로드 중인 SDK 이름이
     `zephyr-sdk-`로 시작하는 공식 SDK인지 확인하세요
   - 낯선 이름이 보이면 **자동 흐름을 중단하고 처음부터 방법 B(수동 CLI)로
     다시 시작하세요** - 실제로 이 문제가 발생했을 때, GUI의 자동 흐름보다
     CLI가 훨씬 예측 가능하고 안정적이었습니다

7. **Python 인터프리터 연결**
   - VS Code가 west/pip 관련 스크립트에 어떤 Python을 쓸지 알아야 합니다
   - 명령 팔레트 → **`Python: Select Interpreter`** → 확장이 만든 가상환경
     (`.venv`, 보통 workspace 폴더 안)을 선택합니다. 목록에 없으면 "Enter
     interpreter path..." → "Find..."로 `.venv\Scripts\python.exe`를 직접
     지정하세요
   - Zephyr IDE 확장이 별도의 Python 경로 설정을 갖고 있을 수도 있습니다 -
     `Ctrl+,`(설정) → Workspace 탭 → `zephyr-ide` 검색 → Python 경로 필드가
     있으면 동일하게 설정하세요

8. 위 과정이 모두 성공하면 **3단계(새 프로젝트 만들기)**로 넘어갑니다

> 실제로는 **4단계(Host Tools)**와 **6단계(잘못된 SDK)**에서 가장 많이
> 막힙니다. 계속 막힌다면 GUI를 반복 시도하기보다, 아래 **방법 B**로 west
> workspace를 먼저 CLI로 만든 다음 `Zephyr IDE: Setup Workspace from
> Current Directory` 명령으로 확장이 그 workspace를 인식하게 하는 편이
> 더 안정적입니다.

### 방법 B — 수동 설치 (터미널 CLI; 문제 발생 시 더 안정적 · 권장)

> 💡 실제 트러블슈팅을 여러 차례 거치며 정리된 순서입니다. 비ASCII 계정명을
> 쓰는 Windows 환경에서도 끝까지 문제없이 동작했으므로, **처음부터 이
> 방법을 쓰는 것을 권장합니다.**

**핵심 원칙**: Python과 Zephyr SDK 툴체인의 설치 위치를 **ASCII 전용
경로로 직접 지정**합니다(계정명 자체에 비ASCII 문자가 있든 없든 이 방법은
항상 동작합니다).

#### B-1. Python을 ASCII 전용 경로에 설치 (Windows 계정명에 비ASCII 문자가 있다면 필수)

`winget`으로 설치하면 기본 위치(사용자 폴더 아래)에 들어가서 비ASCII 경로
문제가 다시 생길 수 있습니다. 대신 [python.org](https://www.python.org/downloads/)에서
**Python 3.12** 설치파일을 직접 받으세요(3.13 이상은 `hidapi` 같은 일부
패키지의 사전빌드 wheel이 아직 없어서 설치가 실패하는 경우가 확인됐습니다).

1. 설치파일 실행 → **"Customize installation"** 선택(Install Now를 누르면
   경로를 지정할 수 없습니다)
2. Optional Features → 기본값 유지, Next
3. Advanced Options → **"Customize install location"**에 ASCII 전용
   경로 입력(예: `D:\winapp\python\Python312`)
4. 설치

확인:
```powershell
D:\winapp\python\Python312\python.exe --version
```

(계정명이 이미 ASCII 전용이라면 이 단계는 건너뛰고 `winget install
Python.Python.3.12`로 간편하게 설치해도 됩니다)

#### B-2. Workspace 폴더 + 전용 가상환경(venv) 생성

```powershell
mkdir D:\work\zephyrproject
cd D:\work\zephyrproject
D:\winapp\python\Python312\python.exe -m venv .venv
.venv\Scripts\Activate.ps1        # macOS/Linux: source .venv/bin/activate
```

(프롬프트 앞에 `(.venv)`가 붙으면 활성화된 것입니다 - 이후 모든 명령은 이
상태에서 실행하세요)

#### B-3. west 설치

```powershell
python -m pip install west
```

#### B-4. west Workspace 초기화 + Zephyr 소스/HAL 모듈 다운로드

```powershell
python -m west init -m https://github.com/zephyrproject-rtos/zephyr --mr main .
python -m west update              # 네트워크에 따라 수백MB~1GB 이상, 시간이 걸릴 수 있음
```

#### B-5. Zephyr 스크립트 의존성 설치

```powershell
# zephyr/scripts 폴더 "안에서" 실행해야 함
# (requirements.txt가 같은 폴더의 다른 requirements-*.txt 파일들을 상대경로로 참조하기 때문)
cd zephyr\scripts
python -m pip install -r requirements.txt
cd ..\..
```

#### B-6. Zephyr SDK 설치 (ASCII 전용 경로로)

```powershell
python -m west sdk install --install-base D:\work\zephyr_toolchains
```

> ⚠️ 과거에 `--install-base` 없이 `west sdk install`을 한 번이라도 실행한
> 적이 있다면, west가 기본 위치(`C:\Users\<계정명>\zephyr-sdk-x.y.z` -
> 계정명이 비ASCII라면 그 경로 포함)에 이미 설치된 SDK를 찾아 재사용하면서
> `--install-base`가 무시된 것처럼 보일 수 있습니다. 이 경우 기존 설치를
> 삭제하고(`Remove-Item -Recurse -Force`) CMake 패키지 레지스트리 항목도
> 함께 제거한 뒤(`Remove-Item -Path
> "HKCU:\Software\Kitware\CMake\Packages\Zephyr-sdk" -Recurse -Force`)
> 다시 시도하세요. 자세한 내용은 `ZEPHYR_SETUP_TROUBLESHOOTING.md` 참고.

#### B-7. 플래싱 도구 설치 (esptool 등)

```powershell
python -m west packages pip --install
```

#### 설치 확인

```powershell
python -m west --version
python -m west boards | findstr esp32s3    # macOS/Linux: grep esp32s3
```

`esp32s3_devkitc` 같은 ESP32-S3 관련 보드 타겟이 뜨면 정상입니다.

> 💡 이 순서에 `west zephyr-export`가 의도적으로 빠져 있습니다 - west
> workspace 안에서 `west build`로 빌드하는 일반적인 경우엔 west가
> `ZEPHYR_BASE`를 CMake에 자동으로 전달하므로 이 단계가 **불필요**합니다
> (Zephyr 공식 GitHub 디스커션으로 확인됨). workspace 밖에 있는
> "freestanding app"을 CMake만으로 직접 빌드하는 특수한 경우에만 필요합니다.

> ⚠️ `west init`/`west update` 중 `PermissionError: Access is denied`가
> 나거나, `requirements.txt` 설치 중 `hidapi` 빌드가 실패하거나, `west sdk
> install`이 `7z`를 못 찾겠다고 하는 경우 - 전부 실제로 확인된 이슈입니다.
> **원인과 해결 순서는 `ZEPHYR_SETUP_TROUBLESHOOTING.md`를 참고하세요.**

### VS Code를 west Workspace에 연결하기 (방법 B로 CLI 설치한 경우)

방법 B로 CLI를 통해 workspace를 직접 만들었다면, VS Code의 Zephyr IDE
확장이 이를 인식하도록 연결해야 합니다.

1. VS Code에서 방금 만든 workspace 폴더(`zephyrproject`)를 엽니다
2. 명령 팔레트 → **`Zephyr IDE: Setup Workspace from Current Directory`**
   실행
3. GUI와 CLI가 같은 Python/SDK를 가리키도록, 설정(`Ctrl+,`)에서 아래 두
   값을 CLI에서 쓴 경로와 일치시킵니다:
   ```json
   {
     "zephyr-ide.venvFolder": "D:\\work\\zephyrproject\\.venv",
     "zephyr-ide.toolchainDirectory": "D:\\work\\zephyr_toolchains"
   }
   ```
   이 값들을 맞춰두지 않으면 GUI가 CLI와 다른 venv/SDK를 참조하게 되어
   "PowerShell에서는 되는데 GUI에서는 안 된다" 같은 혼란스러운 상황이
   생길 수 있습니다.

---

## 3단계. 새 프로젝트 만들기

> 💡 **파일을 직접 만들기보다는, 이미 완성돼 있는 공식 샘플을 쓰는 것을
> 권장합니다.** `prj.conf`를 빠뜨리는 것 같은 실수가 흔하므로, west
> workspace에 이미 포함된 `zephyr/samples/hello_world`를 그대로 쓰는 게
> 훨씬 안전합니다.

### 권장 - 기존 샘플 사용 (CLI)

```powershell
cd zephyr\samples\hello_world
```

이 폴더에는 이미 `CMakeLists.txt`, `prj.conf`, `src/main.c`가 완전히
갖춰져 있습니다. 바로 4단계의 빌드 명령으로 넘어가세요.

### Zephyr IDE 확장(GUI)을 쓰는 경우

1. Zephyr IDE 패널 → **Create Project** 클릭
2. **Select Sample Project** 검색창이 나오면, 목록이 비어 보여도 없는 게
   아니니 **`hello`를 직접 입력**해 필터링하세요. `hello_world`는 Zephyr
   핵심 샘플이라 workspace에 항상 포함돼 있습니다
3. 그래도 안 보이면 **`Zephyr IDE: Add Project`** 명령으로 다음 경로를
   직접 지정하세요:
   ```
   <workspace 폴더>\zephyr\samples\hello_world
   ```

### 직접 새 프로젝트를 만들고 싶다면 (숙련자용, 처음엔 비권장)

익숙해진 뒤 구조를 직접 만들고 싶다면, 아래 항목을 **하나도 빠짐없이**
포함해야 합니다 - 특히 `prj.conf`는 내용이 비어 있어도 되지만, 파일
자체가 없으면 빌드가 실패합니다.

```
my_app/
├── CMakeLists.txt
├── prj.conf              ← 커널 설정(Kconfig) - 이 커리큘럼의 CONFIG_EVENTS, CONFIG_PM 등이 여기 들어감. 이 파일이 없으면 "No prj.conf file(s) was found" 에러
├── boards/
│   └── esp32s3_devkitc.overlay   ← 보드별 하드웨어 설정(7번 랩 등에서 사용, Hello World엔 불필요)
└── src/
    └── main.c
```

최소 `CMakeLists.txt` 예시:
```cmake
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(my_app)
target_sources(app PRIVATE src/main.c)
```

> ⚠️ 보드가 16MB Flash / 8MB PSRAM(N16R8)처럼 특정 메모리 구성을 갖고
> 있다면, `west build` 명령에 `-S flash-16M -S psram-8M` 같은 스니펫
> 플래그를 추가하거나 오버레이 파일에 반영해야 합니다. 먼저 보드
> 데이터시트를 확인하세요.

---

## 4단계. Hello World 작성 및 실행

기존 샘플(`zephyr/samples/hello_world`)을 그대로 쓴다면 작성할 코드가
없습니다 - 아래는 참고용입니다.

### `src/main.c`

```c
#include <zephyr/kernel.h>

int main(void) {
    while (1) {
        printk("Hello, ESP32-S3! (Zephyr)\n");
        k_sleep(K_SECONDS(1));
    }
    return 0;
}
```

### 빌드 · 플래시 · 모니터

```bash
west build -b esp32s3_devkitc/esp32s3/procpu
west flash
west espressif monitor
```

> ⚠️ **보드 이름은 반드시 전체를 다 써야 합니다: `esp32s3_devkitc/esp32s3/procpu`.**
> `esp32s3_devkitc`만 쓰면 아래 에러가 납니다 - Zephyr에서 ESP32-S3는
> **코어마다 별도 이미지를 빌드하는 AMP 구조**이기 때문에(`18_MULTICORE_
> REALITY_LAB.md` 참고), 어느 코어를 타겟할지(`procpu` 또는 `appcpu`)를
> 지정해야 합니다. Hello World처럼 시리얼 콘솔이 필요한 일반적인 경우엔
> 항상 **`procpu`**를 쓰세요.
> ```
> Board qualifiers `esp32s3` for board `esp32s3_devkitc` not found.
> Valid board targets for esp32s3_devkitc are:
>   esp32s3_devkitc/esp32s3/procpu
>   esp32s3_devkitc/esp32s3/appcpu
> ```

Zephyr IDE 확장을 쓴다면 GUI의 **Build** / **Flash** / **Monitor** 버튼으로
동일한 과정을 실행할 수 있습니다.

### 실행 및 확인

- 시리얼 모니터에 `Hello, ESP32-S3! (Zephyr)`가 1초마다 출력되는지 확인
- 아무것도 안 뜨면 보드의 RESET 버튼을 눌러보고, 그래도 안 되면 USB
  케이블/포트를 확인하세요

### 참고 - `build` 폴더 에러가 날 때

이전에 실패한 빌드 시도가 `build` 폴더를 불완전한 상태로 남겼다면
`ninja: error: loading 'build.ninja': The system cannot find the file
specified.` 같은 에러가 날 수 있습니다. 이 경우 그냥 처음부터 다시
구성(pristine build)하세요.

```bash
west build -p always -b esp32s3_devkitc/esp32s3/procpu
```

또는 `build` 폴더를 직접 지우고(`Remove-Item -Recurse -Force build`)
다시 시도해도 결과는 같습니다.

## 설치 체크리스트

- [ ] (Windows 계정명에 비ASCII 문자가 있다면) Python을 ASCII 전용 경로에 설치
- [ ] VS Code에서 빈 폴더 열기(ASCII 전용 경로, 공백 없음)
- [ ] Zephyr IDE 확장 설치 후 VS Code 재시작
- [ ] Host Tools 확인 화면의 모든 항목이 Installed인지 확인(Not
      Available이 있으면 winget으로 설치 후 VS Code 재시작)
- [ ] west workspace 설정 완료 - SDK가 ASCII 전용 경로에 설치됐는지 확인
      (`--install-base` 또는 `zephyr-ide.toolchainDirectory`)
- [ ] `west boards | findstr esp32s3`(Windows) 또는 `grep esp32s3`
      (macOS/Linux)로 보드 타겟 이름 확인
- [ ] Python 인터프리터가 workspace의 `.venv`로 설정됐는지 확인(GUI와
      CLI가 같은 venv를 써야 함)
- [ ] `zephyr/samples/hello_world` 같은 기존 샘플로 프로젝트 준비(3단계)
- [ ] `west build -b esp32s3_devkitc/esp32s3/procpu` → `west flash` →
      모니터로 확인(4단계, **`/esp32s3/procpu` 보드 한정자 필수**)

> `west sdk install`과 최초 `west update`는 다운로드 용량이 크고 시간이
> 걸릴 수 있습니다. 미리 네트워크 상태를 확인하세요.

## 트러블슈팅 (빌드/실행 단계)

> 환경 설정(1~2단계) 중 발생하는 이슈는 **`ZEPHYR_SETUP_TROUBLESHOOTING.md`**를
> 참고하세요. 아래 표는 workspace가 이미 정상 구성된 이후, 빌드/플래시/실행
> 단계에서 생기는 이슈를 다룹니다.

| 증상 | 원인 / 해결 |
|---|---|
| `west boards`에 esp32s3 관련 보드가 안 뜸 | `west update`가 완료 안 됐거나 Espressif HAL 모듈이 없음 - `west update` 재실행 |
| `Board qualifiers 'esp32s3' for board 'esp32s3_devkitc' not found` | 보드 이름에 코어를 명시 안 함 - `esp32s3_devkitc/esp32s3/procpu`로 전체를 쓸 것 |
| `No prj.conf file(s) was found` | 프로젝트를 직접 만들면서 `prj.conf`를 빠뜨림 - 비어 있어도 파일은 존재해야 하며, 기존 샘플(`hello_world`)을 쓰는 게 더 나음 |
| `ninja: error: loading 'build.ninja': ... cannot find the file` | 이전 빌드 실패로 `build` 폴더가 불완전한 상태 - `west build -p always -b <보드>`로 pristine 재빌드 |
| `esptool>=5.0.2 not found in PATH` | 플래싱 도구 미설치 - `west packages pip --install` 실행 |
| 빌드 중 Espressif HAL 관련 blob 에러 | Espressif HAL은 별도 RF 관련 바이너리 blob이 필요 - `west blobs fetch hal_espressif` 실행 |
| `west build`가 보드를 못 찾음 | `west boards \| grep esp32s3`로 정확한 보드 타겟 이름 재확인(Zephyr 버전에 따라 표시 형식이 다를 수 있음) |
| 새 터미널에서 `west: command not found` | venv가 비활성화 상태 - `.venv\Scripts\Activate.ps1`(또는 `source .venv/bin/activate`) 재실행 |
| `cmake.exe`가 종료 코드 `3221226505`(`0xC0000409`)로 크래시 | **비ASCII 경로 문제** - Python/SDK 설치 경로에 비ASCII 문자(계정명 등)가 포함됨. `ZEPHYR_SETUP_TROUBLESHOOTING.md`의 비ASCII 경로 이슈 참고 |
| 시리얼 출력이 안 보임 | `west espressif monitor` 대신 `screen`/`minicom`을 115200 보드레이트로 사용하고, RESET 버튼으로 재시작 |

---

## Zephyr 스케줄링의 핵심 - 우선순위 숫자와 협력형/선점형 구분

**Zephyr에서는 숫자가 작을수록 우선순위가 높습니다.** 그리고 Zephyr는
스레드를 **협력형(cooperative, 음수 우선순위)**과 **선점형(preemptible,
0 이상 우선순위)** 두 가지로 명확히 구분합니다. 이 개념은 커리큘럼 초반
(랩 02, 04)에서 비중 있게 다룹니다.

## 공통 참고사항 (랩 01부터 적용)

- 대부분의 랩은 `printk()`만으로 확인 가능하며, 하드웨어 배선이 필요한
  랩(07번)은 별도로 명시돼 있습니다
- 코드 안의 출력 문자열은 영어로 작성돼 있습니다
- 이후 모든 랩의 빌드 명령은 위 4단계와 동일합니다: `west build -b
  esp32s3_devkitc/esp32s3/procpu` → `west flash` → `west espressif monitor`

## 목차

| # | 파일 | 주제 |
|---|---|---|
| 01 | `01_THREAD_CREATION_LAB.md` | 스레드 생성 기초 (K_THREAD_DEFINE / k_thread_create) |
| 02 | `02_THREAD_PRIORITY_LAB.md` | 우선순위 체계와 협력형/선점형 스레드 |
| 03 | `03_THREAD_LIFECYCLE_LAB.md` | 동적 스레드 생성/종료 |
| 04 | `04_COOPERATIVE_YIELD_LAB.md` | 협력형 스레드와 k_yield - 왜 항상 양보해야 하는가 |
| 05 | `05_PRIORITY_INVERSION_LAB.md` | 우선순위 역전 재현 |
| 06 | `06_IDLE_THREAD_LAB.md` | Idle Thread와 CPU 유휴 시간 |
| 07 | `07_ISR_SEMAPHORE_LAB.md` | 인터럽트(ISR) + k_sem |
| 08 | `08_COUNTING_SEMAPHORE_LAB.md` | Counting Semaphore |
| 09 | `09_MUTEX_LAB.md` | k_mutex vs k_sem, 우선순위 상속 |
| 10 | `10_MSGQ_BASICS_LAB.md` | Message Queue 기초 (k_msgq) |
| 11 | `11_K_POLL_LAB.md` | k_poll - 여러 커널 오브젝트를 동시에 대기 |
| 12 | `12_POLL_SIGNAL_LAB.md` | Poll Signal - 경량 이벤트 |
| 13 | `13_K_EVENT_LAB.md` | k_event - 여러 조건을 동시에 대기 |
| 14 | `14_K_TIMER_LAB.md` | k_timer (일회성 / 주기적) |
| 15 | `15_STACK_MONITORING_LAB.md` | 스택 사용량 모니터링 |
| 16 | `16_DEADLOCK_LAB.md` | 데드락 재현과 회피 |
| 17 | `17_CRITICAL_SECTION_LAB.md` | irq_lock / k_sched_lock / k_spinlock |
| 18 | `18_MULTICORE_REALITY_LAB.md` | ESP32-S3의 멀티코어 - AMP 아키텍처 |
| 19 | `19_POWER_MANAGEMENT_LAB.md` | Zephyr 전력 관리 (prj.conf) |
| 20 | `20_RUNTIME_STATS_LAB.md` | Thread Runtime Stats - CPU 사용률 API |
| 21 | `21_PRODUCER_CONSUMER_LAB.md` | 생산자-소비자 종합 패턴 |
| 22 | `22_ZEPHYR_SUMMARY_LAB.md` | 커리큘럼 전체 정리 |
| 23 | `23_CUSTOM_DEVICE_DRIVER_LAB.md` | 커스텀 디바이스 드라이버 작성 (AHT20 예제) |

## 학습 흐름

- **01~06**: 스레드 자체의 특성 - 생성, 생명주기, 협력형/선점형 스케줄링
- **07~13**: 동기화/통신 도구 - Semaphore, Mutex, Message Queue, k_poll, k_event
- **14~17**: 타이밍 제어와 자원 보호 - Timer, 스택 모니터링, 데드락, 크리티컬 섹션
- **18~20**: ESP32-S3 전용 기능 - 멀티코어(AMP), 전력 관리, 런타임 통계
- **21~23**: 응용 종합 - Producer-Consumer, 커리큘럼 총정리, 커스텀 드라이버
