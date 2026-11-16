## 📘 PowerShell 핵심 참고서

- **대상:** PowerShell 명령어가 익숙하지 않은 Windows 개발자  
- **목적:** 명령어를 외우기보다 필요할 때 찾아서 사용하는 참고 문서

---

### 📌 1. PowerShell 기본 개념

- PowerShell은 Windows에서 파일 관리, 프로그램 실행, 시스템 관리, 개발 작업 자동화 등을 수행하는 명령어 환경입니다.
- CMD와 비슷하지만, 단순 문자열이 아닌 객체(Object)를 다룰 수 있다는 차이가 있습니다.

#### 🔹 명령어 기본 구조

```powershell
Get-ChildItem -Path .\src -Recurse -File
```

| 구성 | 의미 |
|---|---|
| `Get-ChildItem` | 명령어 이름 |
| `-Path` | 경로를 지정하는 옵션 |
| `.\src` | 현재 폴더 아래 src 폴더 |
| `-Recurse` | 하위 폴더까지 검색 |
| `-File` | 파일만 검색 |

- PowerShell 명령어는 일반적으로 `동사-명사` 형태입니다.

- 예를 들어:
  - `Get-Process` : 프로세스 정보 가져오기
  - `Stop-Process` : 프로세스 종료하기
  - `Get-Content` : 파일 내용 읽기
  - `Set-Content` : 파일 내용 설정하기

- 명령어는 대소문자를 구분하지 않습니다.

---

### 📌 2. 경로 이동과 파일 목록

#### 🔹 현재 작업 폴더 확인

```powershell
pwd
```

- 현재 PowerShell이 작업 중인 폴더를 출력합니다.
- 정식 명령어는 `Get-Location`입니다.

#### 🔹폴더 이동

```powershell
cd C:\Work
cd ..
cd .\build
cd ~
```

| 명령 | 설명 |
|---|---|
| `cd C:\Work` | C:\Work 폴더로 이동 |
| `cd ..` | 상위 폴더로 이동 |
| `cd .\build` | 현재 폴더 아래 build로 이동 |
| `cd ~` | 사용자 홈 폴더로 이동 |

#### 🔹 경로 표기법

| 표기 | 의미 |
|---|---|
| `.` | 현재 폴더 |
| `..` | 상위 폴더 |
| `.\src` | 현재 폴더의 src |
| `..\src` | 상위 폴더의 src |
| `C:\Work` | 절대 경로 |
| `~` | 사용자 홈 폴더 |

- 경로에 공백이 있으면 따옴표를 사용합니다.

```powershell
cd "C:\Program Files"
```

#### 🔹 파일과 폴더 목록

```powershell
ls
ls -Force
ls *.cpp
```

- `ls` : 현재 폴더의 파일과 폴더 출력
- `-Force` : 숨김 파일도 표시
- `*.cpp` : 확장자가 cpp인 파일만 표시

- `ls`는 `Get-ChildItem`의 별칭(Alias)입니다.

---

### 📌 3. 파일과 폴더 관리

#### 🔹 폴더 생성

```powershell
New-Item -ItemType Directory -Path .\build
```

- 현재 위치에 build 폴더를 생성합니다.

#### 🔹 빈 파일 생성

```powershell
New-Item -ItemType File -Path .\test.txt
```

#### 🔹 파일 복사

```powershell
Copy-Item .\a.txt .\b.txt
```

- a.txt를 b.txt로 복사합니다.
- 원본 a.txt는 그대로 유지됩니다.

#### 🔹 폴더 전체 복사

```powershell
Copy-Item .\src .\backup -Recurse
```
`-Recurse`는 하위 폴더와 파일까지 복사한다는 의미입니다.

#### 🔹 파일 이동

```powershell
Move-Item .\a.txt .\backup\
```

- a.txt를 backup 폴더로 이동합니다.
- backup 폴더는 미리 존재해야 합니다.

#### 🔹 파일 이름 변경

```powershell
Rename-Item .\old.txt new.txt
```

#### 🔹 파일 존재 여부 확인

```powershell
Test-Path .\test.txt
```

#### 🔹 결과:

```text
True
```

- 파일이 존재하면 True, 없으면 False를 반환합니다.

#### 🔹 파일 삭제

```powershell
Remove-Item .\test.txt
```

#### 🔹 폴더 전체 삭제

```powershell
Remove-Item .\build -Recurse -Force
```

- 옵션 설명:

- `-Recurse` : 하위 폴더까지 삭제
- `-Force` : 숨김 파일이나 읽기 전용 항목 등도 삭제 대상으로 처리

- **주의:** Remove-Item은 일반적으로 휴지통을 거치지 않습니다.
- 삭제하기 전에 다음 명령으로 확인하는 것이 안전합니다.

```powershell
Remove-Item .\build -Recurse -WhatIf
```

`-WhatIf`는 실제로 삭제하지 않고 어떤 작업이 수행될지 보여줍니다.

---

### 📌 4. 파일 내용 읽기와 쓰기

#### 🔹 파일 내용 출력

```powershell
Get-Content .\log.txt
```
- 파일 내용을 화면에 출력합니다.

#### 🔹 마지막 30줄 출력

```powershell
Get-Content .\log.txt -Tail 30
```
- 로그 파일을 확인할 때 유용합니다.

#### 🔹 실시간 로그 확인

```powershell
Get-Content .\app.log -Tail 10 -Wait
```

- 파일 끝의 10줄을 출력하고, 이후 추가되는 내용을 계속 보여줍니다.
- 종료하려면 `Ctrl+C`를 누릅니다.

#### 🔹 파일 내용 쓰기

```powershell
Set-Content .\output.txt "Hello"
```

- output.txt에 Hello를 기록합니다.
- 기존 파일이 있다면 내용을 덮어씁니다.

#### 🔹 파일 끝에 내용 추가

```powershell
Add-Content .\output.txt "World"
```
- 기존 내용을 유지하고 마지막에 World를 추가합니다.

#### 🔹 UTF-8로 저장

```powershell
Set-Content .\output.txt "한글 테스트" -Encoding utf8
```

- **주의:** Windows PowerShell 5.1과 PowerShell 7은 UTF-8 BOM 처리 방식에 차이가 있습니다.

---

### 📌 5. 파일 검색

#### 🔹 특정 확장자 검색

```powershell
Get-ChildItem . -Recurse -File -Filter *.cpp
```

- 현재 폴더와 모든 하위 폴더에서 cpp 파일을 검색합니다.

#### 🔹 특정 이름 검색

```powershell
Get-ChildItem . -Recurse -File -Filter *test*
```

- 파일 이름에 test가 포함된 파일을 검색합니다.

#### 🔹 파일 내용에서 문자열 검색

```powershell
Select-String -Path .\*.log -Pattern "error"
```

- 현재 폴더의 log 파일에서 error가 포함된 줄을 출력합니다.

#### 🔹 하위 폴더까지 내용 검색

```powershell
Get-ChildItem . -Recurse -File -Filter *.cpp |
    Select-String -Pattern "NurbsCurve"
```

- 모든 cpp 파일에서 NurbsCurve 문자열을 검색합니다.

#### 🔹 큰 파일 검색

```powershell
Get-ChildItem . -Recurse -File |
    Where-Object { $_.Length -gt 100MB }
```
- 100MB보다 큰 파일만 검색합니다.
- 여기서:
  - `$_` : 현재 처리 중인 파일
  - `.Length` : 파일 크기(Byte)
  - `-gt` : 초과(Greater Than)
  - `100MB` : 100메가바이트

---

### 📌 6. 파이프라인과 객체 처리

- PowerShell에서 `|`는 앞 명령어의 결과를 다음 명령어로 전달합니다.

```powershell
Get-Process | Sort-Object CPU -Descending
```

- 실행 순서:
  - 1. `Get-Process` : 프로세스 목록을 가져옵니다.
  - 2. `|` : 가져온 목록을 다음 명령어에 전달합니다.
  - 3. `Sort-Object CPU` : CPU 속성을 기준으로 정렬합니다.
  - 4. `-Descending` : 큰 값부터 정렬합니다.

#### 🔹 필요한 속성만 출력

```powershell
Get-Process | Select-Object Name, Id, CPU
```

- 프로세스 이름, ID, CPU 시간만 표시합니다.

#### 🔹 상위 5개 출력

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 5 Name, Id, CPU
```

- CPU 누적 사용 시간이 가장 큰 프로세스 5개를 출력합니다.
- 참고로 `CPU`는 현재 CPU 사용률(%)이 아니라 누적 CPU 사용 시간(초)입니다.

#### 🔹 조건에 맞는 항목만 선택

```powershell
Get-Process |
    Where-Object { $_.CPU -gt 10 }
```

CPU 누적 시간이 10초를 초과한 프로세스만 출력합니다.

#### 🔹 비교 연산자

| 연산자 | 의미 |
|---|---|
| `-eq` | 같다 |
| `-ne` | 같지 않다 |
| `-gt` | 크다 |
| `-ge` | 크거나 같다 |
| `-lt` | 작다 |
| `-le` | 작거나 같다 |
| `-like` | 와일드카드 패턴 비교 |
| `-match` | 정규식 비교 |

#### 🔹 예제:

```powershell
$x = 10

$x -eq 10
$x -gt 5
$x -lt 20
```

- 결과는 모두 True입니다.

---

### 📌 7. 변수와 환경 변수

#### 🔹 일반 변수

```powershell
$name = "CAD"
$count = 10

Write-Output $name
Write-Output $count
```

- PowerShell 변수는 `$`로 시작합니다.

#### 🔹 문자열과 변수

```powershell
$name = "CAD"

"Project: $name"
'Project: $name'
```

#### 🔹 결과:

```text
Project: CAD
Project: $name
```

- 큰따옴표 `" "` : 변수 값을 치환합니다.
- 작은따옴표 `' '` : 문자 그대로 처리합니다.

#### 🔹 환경 변수 확인

```powershell
$env:PATH
```

- 현재 PATH 환경 변수를 출력합니다.

#### 🔹 환경 변수 설정

```powershell
$env:MY_FLAG = "1"
```

- 현재 PowerShell 세션에서 환경 변수를 설정합니다.
- 이 설정은 영구적으로 저장되지 않습니다.

---

### 📌 8. 프로그램과 프로세스 관리

#### 🔹 실행 중인 프로세스 확인

```powershell
Get-Process
```

#### 🔹 특정 프로세스 검색

```powershell
Get-Process | Where-Object ProcessName -like "*Visual*"
```

#### 🔹 프로그램 실행

```powershell
Start-Process notepad.exe
```

- 메모장을 실행합니다.

#### 🔹 현재 폴더의 프로그램 실행

```powershell
.\test.exe
```

- PowerShell에서는 현재 폴더의 실행 파일을 실행할 때 `.\`를 붙이는 것이 일반적입니다.

#### 🔹 공백이 있는 경로의 프로그램 실행

```powershell
& "C:\Program Files\CMake\bin\cmake.exe" --version
```

- `&`는 호출 연산자(Call Operator)입니다.
- 문자열로 지정한 프로그램 경로를 실행할 때 사용합니다.

#### 🔹 프로세스 종료

```powershell
Stop-Process -Id 1234
```

- 프로세스 ID가 1234인 프로그램을 종료합니다.
- 종료하기 전에 다음 명령으로 확인합니다.

```powershell
Get-Process -Id 1234
```

---

### 📌 9. C++ / CMake 개발에서 사용하는 명령

#### 🔹 CMake 프로젝트 구성

```powershell
cmake -S . -B build
```

#### 🔹 옵션:

- `-S .` : 현재 폴더를 소스 폴더로 지정
- `-B build` : build 폴더에 빌드 파일 생성

#### 🔹 Release 빌드

```powershell
cmake --build build --config Release
```

#### 🔹 Debug 빌드

```powershell
cmake --build build --config Debug
```

#### 🔹 병렬 빌드

```powershell
cmake --build build --config Release --parallel 8
```

`--parallel 8`은 최대 8개의 병렬 작업으로 빌드하도록 요청합니다.

#### 🔹 빌드 후 실행 코드 확인

```powershell
$LASTEXITCODE
```

- 마지막으로 실행한 외부 프로그램의 종료 코드를 확인합니다.
- 일반적으로:
  - `0` : 정상 종료
  - `0` 이외 : 오류 또는 비정상 종료
- 단, 정확한 의미는 프로그램마다 다릅니다.

---

### 📌 10. PowerShell 스크립트 실행

- PowerShell 스크립트 파일의 확장자는 `.ps1`입니다.
- 예를 들어 `build.ps1` 파일에 다음 내용을 저장할 수 있습니다.

```powershell
Write-Output "Build Start"

cmake -S . -B build
cmake --build build --config Release

Write-Output "Build Finished"
```

#### 🔹 스크립트 실행

```powershell
.\build.ps1
```

#### 🔹 실행 정책 확인

```powershell
Get-ExecutionPolicy -List
```
- PowerShell은 실행 정책에 따라 스크립트 실행을 제한할 수 있습니다.
- 정책을 변경하기 전에 스크립트의 출처와 내용을 확인해야 합니다.

---

### 📌 11. 오류 처리

#### 🔹 try / catch

```powershell
try {
    Get-Content .\missing.txt -ErrorAction Stop
}
catch {
    Write-Error "파일 읽기 실패: $_"
}
```

#### 🔹 설명:
- `try` : 오류가 발생할 수 있는 작업
- `catch` : 오류가 발생했을 때 실행
- `-ErrorAction Stop` : 오류를 중단 오류로 처리
- `$_` : catch 내부에서는 현재 오류 정보

#### 🔹 명령 실행 성공 여부

```powershell
$?
```

- 직전 PowerShell 명령의 성공 여부를 나타냅니다.
  - `True` : 성공
  - `False` : 실패

#### 🔹 외부 프로그램 종료 코드

```powershell
$LASTEXITCODE
```

- CMake, Python, C++ 실행 파일 등의 종료 코드를 확인할 때 사용합니다.

---

### 📌 12. CMD와 PowerShell의 차이

| 기능 | CMD | PowerShell |
|---|---|---|
| 현재 폴더 | `cd` | `pwd` |
| 폴더 이동 | `cd` | `cd` |
| 파일 목록 | `dir` | `ls` |
| 파일 복사 | `copy` | `Copy-Item` |
| 파일 이동 | `move` | `Move-Item` |
| 파일 삭제 | `del` | `Remove-Item` |
| 환경 변수 읽기 | `%PATH%` | `$env:PATH` |
| 현재 폴더 프로그램 실행 | `test.exe` | `.\test.exe` |
| 화면 지우기 | `cls` | `cls` |

- PowerShell은 CMD와 일부 명령어가 비슷하지만, 내부적으로 객체 기반 명령어를 사용합니다.

---

### 📌 13. 출력 리디렉션

#### 🔹 출력을 파일에 저장

```powershell
Get-Process > .\process.txt
```

- 기존 파일이 있으면 덮어씁니다.

#### 🔹 파일 끝에 추가

```powershell
Get-Date >> .\process.txt
```

- 기존 파일 내용 뒤에 추가합니다.

#### 🔹 출력과 오류를 함께 저장

```powershell
.\test.exe *> .\result.log
```

- PowerShell의 모든 출력 스트림을 파일로 리디렉션합니다.
- 단, 외부 프로그램의 출력 인코딩과 스트림 처리에는 버전별 차이가 있을 수 있습니다.

---

### 📌 14. 도움말과 명령어 검색

#### 🔹 명령어 도움말

```powershell
Get-Help Get-ChildItem
```

#### 🔹 사용 예제 확인

```powershell
Get-Help Get-ChildItem -Examples
```

#### 🔹 상세 도움말

```powershell
Get-Help Get-ChildItem -Detailed
```

#### 🔹 관련 명령어 검색

```powershell
Get-Command *Process*
```

#### 🔹 별칭 확인

```powershell
Get-Alias ls
```

#### 🔹 PowerShell 버전 확인

```powershell
$PSVersionTable.PSVersion
```

---

### 📌 15. 가장 먼저 기억할 명령어 10개

| 명령어 | 용도 |
|---|---|
| `pwd` | 현재 폴더 확인 |
| `cd` | 폴더 이동 |
| `ls` | 파일 목록 |
| `Get-Help` | 명령어 도움말 |
| `Test-Path` | 파일 존재 확인 |
| `Copy-Item` | 파일 복사 |
| `Move-Item` | 파일 이동 |
| `Get-Content` | 파일 내용 읽기 |
| `Select-String` | 파일 내용 검색 |
| `Get-Process` | 프로세스 확인 |

---

### 📌 주의 사항

- 1. `Remove-Item -Recurse -Force`는 대량의 파일을 삭제할 수 있습니다.
- 2. 삭제하기 전에 `-WhatIf`로 작업 대상을 확인하는 것이 좋습니다.
- 3. `Set-Content`와 `>`는 기존 파일 내용을 덮어쓸 수 있습니다.
- 4. `Stop-Process`는 실행 중인 프로그램을 강제로 종료할 수 있습니다.
- 5. 외부에서 받은 `.ps1` 파일은 내용을 확인한 후 실행해야 합니다.
- 6. Windows PowerShell 5.1과 PowerShell 7은 인코딩 및 일부 명령 동작이 다를 수 있습니다.

---

- **핵심:** PowerShell 명령어를 모두 외울 필요는 없습니다.
- `Get-Help`, `Get-Command`, `Get-Member`를 활용하면 필요한 명령어와 객체 속성을 확인할 수 있습니다.

---

