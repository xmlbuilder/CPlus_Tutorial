# macOS 터미널 및 시스템 API 핵심 참고서

> **대상:** PowerShell을 참고해 macOS 명령어를 익히려는 C/C++ 개발자  
> **기준:** macOS 기본 zsh와 BSD 계열 사용자 명령어  
> **목적:** Linux와 비슷한 작업을 하되 macOS의 차이를 이해하기

macOS 기본 대화형 셸은 일반적으로 **zsh**입니다. 아래 예제는 대부분 zsh와 bash에서 동일하게 작동합니다. `bash` 전용 스크립트는 `bash script.sh`로 실행하세요.

## 1. 터미널 기본 개념

터미널에서 사용하는 명령은 **커널 API 자체가 아닙니다**. `bash`/`zsh`가 명령을 해석하고, `ls`, `find` 같은 프로그램이 필요에 따라 POSIX 시스템 호출을 사용합니다. `#` 뒤는 주석입니다.

```sh
ls -la ./src
```

- `ls`: 파일과 폴더 목록을 출력합니다.
- `-l`: 권한, 소유자, 크기, 수정 시간 등을 자세히 표시합니다.
- `-a`: 이름이 `.`으로 시작하는 숨김 항목도 표시합니다.
- `./src`: 현재 폴더 아래 `src` 경로입니다.

| 경로 | 의미 |
|---|---|
| `.` | 현재 디렉터리 |
| `..` | 부모 디렉터리 |
| `./build` | 현재 디렉터리 아래 build |
| `../src` | 부모 디렉터리 아래 src |
| `~` | 사용자 홈 디렉터리 |
| `/tmp` | 루트(`/`)에서 시작하는 절대 경로 |

공백이 있는 경로는 `cd "My Projects"`처럼 따옴표로 묶습니다. macOS의 기본 APFS 볼륨은 흔히 대소문자를 구분하지 않지만, 대소문자 구분 볼륨도 만들 수 있습니다. 실제 파일시스템 설정을 확인하세요.

## 2. 위치 이동과 목록

```sh
pwd                 # 현재 위치 출력
cd ~/Projects       # 홈 아래 Projects로 이동
cd ..               # 상위 폴더 이동
cd -                # 직전 작업 폴더로 복귀
ls                  # 현재 폴더 목록
ls -lah             # 숨김 항목 포함, 크기를 읽기 쉽게 표시
```

`cd`는 셸 내장 명령입니다. `ls -h`는 `-l`과 함께 사용하면 파일 크기를 KB/MB 등으로 표시합니다.

## 3. 파일 및 디렉터리 관리

```sh
mkdir -p build/output         # 중간 폴더까지 생성; 이미 있어도 오류 없음
touch test.txt                # 파일이 없으면 생성, 있으면 수정 시간 갱신
cp a.txt b.txt                # 원본을 남기고 복사
cp -R src backup              # 폴더를 재귀적으로 복사
mv a.txt backup/              # 파일 이동 (backup은 미리 생성)
mv old.txt new.txt            # 파일 이름 변경
test -f test.txt && echo yes  # 일반 파일이면 yes 출력
test -d build && echo yes     # 디렉터리이면 yes 출력
```

`cp`는 기존 대상 파일을 덮어쓸 수 있습니다. `cp -i`와 `mv -i`는 덮어쓰기 전에 질문합니다. `touch`는 파일 내용을 초기화하지 않습니다.

### 삭제는 신중하게

```sh
ls -la ./build                 # 삭제 전 내용 확인
rm -i test.txt                 # 삭제 전 확인
rm -ri ./build                 # 하위 항목 삭제 시 확인 요청
# rm -rf ./build               # 확인 없이 재귀 삭제: 주의!
```

`rm`은 일반적으로 휴지통을 거치지 않습니다. **PowerShell의 `-WhatIf`에 해당하는 표준 `rm` 옵션은 없습니다.** `ls`, `find`로 대상부터 확인하세요. 특히 변수로 경로를 전달할 때 빈 값인지 확인하세요.

## 4. 파일 내용 확인과 기록

```sh
cat log.txt                       # 파일 전체 내용
head -n 20 log.txt                # 처음 20줄
tail -n 30 log.txt                # 마지막 30줄
tail -f app.log                   # 추가되는 로그를 계속 표시 (Ctrl+C 종료)
less app.log                      # 페이지 단위 탐색 (q로 종료)
printf '%s\n' 'Hello' > out.txt   # 파일 덮어쓰기
printf '%s\n' 'World' >> out.txt  # 파일 끝에 추가
```

`>`는 덮어쓰기, `>>`는 추가입니다. `cat`은 대형 로그보다 작은 텍스트에 적합합니다. 기본 터미널은 UTF-8을 사용하도록 설정하는 것이 좋습니다.

## 5. 파일 이름·내용 검색

```sh
find . -type f -name '*.cpp'           # 하위 폴더의 cpp 파일 찾기
find . -type f -iname '*test*'         # 대소문자 무시한 이름 검색
find . -type f -size +100M            # 100 MiB보다 큰 파일 찾기
grep -n 'error' app.log                # 일치한 줄 번호와 내용
grep -RIn --include='*.cpp' 'NurbsCurve' .
```

- `find .`: 현재 폴더부터 재귀 검색합니다.
- `-type f`: 일반 파일만 선택합니다.
- `-name`: 파일명 패턴입니다. `'*.cpp'`의 따옴표는 셸이 먼저 `*`를 확장하지 못하게 합니다.
- `grep -R`: 하위 폴더 재귀 검색, `-I`: 바이너리 파일 무시, `-n`: 줄 번호 표시입니다.
- `find -size +100M`의 `M`은 1,048,576바이트 단위이며 파일 크기를 단위로 올림해 비교합니다.

## 6. 파이프라인과 필터

```sh
ps aux | grep '[c]make'       # 프로세스 목록에서 cmake 문자열 검색
find . -type f | wc -l        # 파일 경로 출력 줄 수 계산
ls -l | head -n 5             # 출력 앞부분만 보기
```

`|`는 앞 프로그램의 **표준 출력 텍스트**를 뒤 프로그램의 표준 입력으로 전달합니다. PowerShell의 객체 파이프라인과 다릅니다. `grep`은 문자열 필터, `wc -l`은 줄 수 계산, `head`는 앞부분 출력입니다. 파일명에 줄바꿈이 있으면 `find ... | wc -l`은 정확한 파일 개수가 아닐 수 있습니다.

### 셸 조건 비교

```sh
x=10
[ "$x" -eq 10 ] && echo equal     # 숫자가 같으면 출력
[ -f ./test.txt ] && echo exists # 파일이면 출력
```

`-eq/-ne/-gt/-ge/-lt/-le`는 정수 비교입니다. 문자열은 `[ "$a" = "$b" ]`로 비교합니다. 변수 대입에는 `x = 10`처럼 공백을 넣지 않습니다.

## 7. 변수와 환경 변수

```sh
name='CAD'                 # 셸 변수
printf '%s\n' "$name"      # 변수 값 출력
printf '%s\n' '$name'      # 작은따옴표: 문자 그대로 출력
printf '%s\n' "$PATH"      # 실행 파일 검색 경로 확인
export MY_FLAG=1           # 자식 프로세스에도 전달할 환경 변수
unset MY_FLAG              # 변수 제거
```

큰따옴표 안에서는 `$name`이 값으로 바뀌며, 작은따옴표 안에서는 치환되지 않습니다. `export`는 현재 셸과 이후 실행되는 자식 프로세스에 적용되며 영구 설정은 아닙니다.

## 8. 프로그램과 프로세스

```sh
./tool                       # 현재 폴더의 실행 파일 실행
./tool --help                # 프로그램 옵션 확인
ps aux                       # 프로세스 목록
ps -p 1234 -o pid,comm       # 특정 PID 확인
kill -TERM 1234              # 정상 종료 요청
# kill -KILL 1234            # 강제 종료: 최후의 수단
```

`./tool`처럼 현재 디렉터리를 명시해야 하는 경우가 많습니다. `kill`은 이름과 달리 프로세스에 신호를 보냅니다. `TERM`은 종료 요청, `KILL`은 즉시 강제 종료 신호입니다. 먼저 PID가 맞는지 확인하세요.

## 9. C/C++ 및 CMake 개발

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 8
ctest --test-dir build --output-on-failure
./build/my_test
printf 'exit code: %s\n' "$?"
```

- `-S .`: 현재 소스 폴더, `-B build`: 빌드 폴더입니다.
- `CMAKE_BUILD_TYPE=Release`: Ninja/Unix Makefiles 등 **단일 구성 생성기**에서 Release 설정입니다.
- `--parallel 8`: 병렬 빌드 작업 수를 최대 8개로 지정합니다.
- `$?`: 바로 직전 명령의 종료 상태입니다. 일반적으로 0은 성공입니다. 다른 명령을 실행하기 전에 확인하세요.
- Xcode 같은 다중 구성 생성기에서는 `cmake --build build --config Release`를 사용합니다.

## 10. 셸 스크립트와 오류 처리

`build.sh` 예시:

```bash
#!/usr/bin/env bash
set -e
cmake -S . -B build
cmake --build build
printf '%s\n' 'Build finished'
```

```sh
bash ./build.sh             # 실행 권한 없이 bash로 실행
chmod +x ./build.sh         # 실행 권한 부여
./build.sh                  # 직접 실행
```

`#!/usr/bin/env bash`는 bash를 찾아 실행한다는 의미입니다. `set -e`는 많은 일반적인 실패에서 스크립트를 중단하지만, `if`, `&&`, 파이프라인 등 예외가 있어 완전한 오류 처리 방식은 아닙니다. 중요한 명령은 `if ! command; then ... fi`처럼 명시적으로 검사하세요.

## 11. 출력과 오류 리디렉션

```sh
./tool > result.txt              # 표준 출력만 덮어쓰기
./tool >> result.txt             # 표준 출력 추가
./tool 2> error.log              # 표준 오류만 저장
./tool > all.log 2>&1            # 표준 출력과 오류를 같은 파일로
./tool | tee output.log          # 화면과 파일에 동시에 출력
```

`1`은 표준 출력, `2`는 표준 오류입니다. `2>&1`은 오류를 현재 표준 출력 대상으로 보냅니다. `tee -a`는 파일에 추가합니다.

## 12. 도움말 및 버전 확인

```sh
command -v cmake             # 실행될 명령 경로/종류 확인
cmake --version              # CMake 버전
bash --version               # bash 버전
man find                     # find 설명서 (q 종료)
```

`man`은 시스템 매뉴얼이며, 많은 명령이 `--help`를 지원하지만 모든 명령이 지원하는 것은 아닙니다.

## 13. C/C++에서 사용하는 POSIX API 대응표

> 다음은 셸 명령과 **유사한 기능을 제공하는 라이브러리 함수/시스템 호출**입니다. 각 명령이 반드시 표의 함수를 그대로 호출한다는 뜻은 아닙니다. POSIX API와 실제 커널 syscall의 경계는 OS 및 libc 구현에 따라 다릅니다.

| 작업 | 대표 C/POSIX API | 주요 헤더 |
|---|---|---|
| 현재 경로 | `getcwd()` | `<unistd.h>` |
| 경로 이동 | `chdir()` | `<unistd.h>` |
| 디렉터리 열거 | `opendir()`, `readdir()`, `closedir()` | `<dirent.h>` |
| 파일 정보 | `stat()`, `lstat()` | `<sys/stat.h>` |
| 디렉터리 생성 | `mkdir()` | `<sys/stat.h>` |
| 파일 이동/이름 변경 | `rename()` | `<stdio.h>` |
| 파일 삭제 | `unlink()` | `<unistd.h>` |
| 빈 디렉터리 삭제 | `rmdir()` | `<unistd.h>` |
| 파일 열기/읽기/쓰기 | `open()`, `read()`, `write()`, `close()` | `<fcntl.h>`, `<unistd.h>` |
| 프로세스 생성/실행 | `fork()`, `execve()`, `posix_spawn()` | `<unistd.h>`, `<spawn.h>` |
| 프로세스 종료 대기 | `waitpid()` | `<sys/wait.h>` |
| 신호 전송 | `kill()` | `<signal.h>` |
| 환경 변수 | `getenv()`, `setenv()`, `unsetenv()` | `<stdlib.h>` |
| 파일 접근 권한 | `chmod()` | `<sys/stat.h>` |

`cp`, `find`, `grep`처럼 복합적인 명령은 단일 커널 API로 일대일 대응되지 않습니다. C++17 이상에서는 `<filesystem>`의 `std::filesystem::copy`, `exists`, `directory_iterator` 등도 고려할 수 있습니다.

## 14. macOS에서 특히 알아둘 내용

```sh
sw_vers                       # macOS 버전
uname -m                      # CPU 아키텍처 (arm64/x86_64)
sysctl -n hw.memsize          # 물리 메모리 바이트 수
open .                        # 현재 폴더를 Finder에서 열기
open -a TextEdit ./test.txt   # TextEdit로 파일 열기
pbcopy < ./test.txt           # 파일 내용을 클립보드에 복사
pbpaste                       # 클립보드 내용 출력
df -h                         # 디스크 공간 확인
du -sh ./build                # 폴더 크기 확인
```

### GNU/Linux와 다른 옵션

- macOS 기본 `sed`는 BSD 계열입니다. 제자리 편집은 `sed -i '' 's/old/new/g' file.txt`처럼 백업 확장자 인자를 지정합니다. Linux GNU sed의 `sed -i 's/old/new/g' file.txt`와 다릅니다.
- macOS 기본 `stat`은 `stat -f '%z' file.txt`로 파일 크기를 표시합니다. GNU/Linux에서는 `stat -c '%s' file.txt`가 일반적입니다.
- macOS 기본 `date`는 GNU `date -d` 옵션을 지원하지 않습니다.
- macOS의 `find`, `grep`, `ls`는 GNU 도구와 옵션이 일부 다릅니다. 인터넷 예제를 그대로 복사하기 전에 `man`으로 확인하세요.
- `brew`는 Homebrew를 설치한 경우에만 사용할 수 있으며 macOS 기본 제공 명령은 아닙니다.

### macOS의 시스템 API

- macOS는 Darwin/XNU 커널을 사용하며 POSIX API를 제공합니다.
- `kqueue()`, `kevent()` (`<sys/event.h>`)는 파일 디스크립터 등 이벤트 감시에 사용됩니다. Linux `epoll`과 동일한 API는 아닙니다.
- FSEvents(CoreServices)는 디렉터리 트리 변경 감시에 사용되는 macOS 프레임워크 API입니다. Linux `inotify`와 API가 다릅니다.
- `libproc`의 `proc_pidinfo()` 등은 macOS 프로세스 정보를 조회하는 데 사용할 수 있습니다. 이는 표준 POSIX API가 아닙니다.
- `open`(터미널 명령)과 `open()`(C 시스템 인터페이스)은 **이름만 같고 다른 기능**입니다.

### 권한과 보안

`sudo`는 관리자 권한 실행입니다. macOS는 SIP(시스템 무결성 보호), 개인정보 보호 권한(TCC) 등으로 인해 `sudo`만으로 모든 위치에 접근할 수 있는 것은 아닙니다. 시스템 보호 기능을 무작정 해제하지 마세요.

## 15. PowerShell과 빠른 비교

| PowerShell | macOS zsh |
|---|---|
| `pwd`, `cd`, `ls` | `pwd`, `cd`, `ls` |
| `Copy-Item a b` | `cp a b` |
| `Move-Item a b` | `mv a b` |
| `Remove-Item file` | `rm file` |
| `Get-Content file` | `cat file` |
| `Get-Content file -Tail 30` | `tail -n 30 file` |
| `Select-String` | `grep` |
| `Get-ChildItem -Recurse` | `find` |
| `$env:PATH` | `$PATH` |
| `Get-Process` | `ps aux` |
| `Stop-Process -Id 1234` | `kill -TERM 1234` |
| `$LASTEXITCODE` | `$?` (직전 명령) |

**처음에는** `pwd`, `cd`, `ls`, `cp`, `mv`, `rm -i`, `cat`, `find`, `grep`, `ps`, `man`부터 익히면 됩니다.
