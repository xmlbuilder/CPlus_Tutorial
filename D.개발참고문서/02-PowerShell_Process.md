## 📘  PowerShell Process 관리 및 분석

- Windows PowerShell 5.1 기준. C++ / CMake / vcpkg 빌드 및 프로그램 디버깅용 참고 자료.

### 📌 1. 주요 명령

| 명령 | 설명 |
|---|---|
| Get-Process | 실행 중인 프로세스 조회 |
| Get-CimInstance | 상세 시스템 정보 |
| Get-Counter | 성능 카운터 |
| Get-WinEvent | 이벤트 및 오류 |
| Get-NetTCPConnection | TCP 연결 |
| Start-Process / Stop-Process | 실행 / 종료 |
| Wait-Process | 종료 대기 |
| Measure-Command | 실행 시간 측정 |
| Get-Member | 객체 속성 및 메서드 |

### 📌 2. 기본 조회

```powershell
Get-Process
Get-Process cl
Get-Process cl,cmake,ninja,make,link -ErrorAction SilentlyContinue
Get-Process -Id 30748
Get-Process *studio*
Get-Process cl | Format-List *
Get-Process cl | Get-Member
```

### 📌 3. CIM 상세 정보

```powershell
Get-CimInstance Win32_Process

# 컴파일 중인 소스와 옵션 확인
Get-CimInstance Win32_Process -Filter "Name='cl.exe'" |
    Select-Object ProcessId, CommandLine | Format-List

Get-CimInstance Win32_Process -Filter "Name='cl.exe'" |
    Select-Object ProcessId, ExecutablePath | Format-List

Get-CimInstance Win32_Process -Filter "Name='cl.exe'" |
    Select-Object Name, ProcessId, ParentProcessId, ExecutablePath,
                  CommandLine, CreationDate | Format-List

Get-CimInstance Win32_Process -Filter "ProcessId=30748" | Format-List *
$p = Get-CimInstance Win32_Process -Filter "ProcessId=30748"
Invoke-CimMethod -InputObject $p -MethodName GetOwner
```

| Property | 의미 |
|---|---|
| Name / ProcessId / ParentProcessId | 이름 / PID / 부모 PID |
| ExecutablePath / CommandLine | 실행 경로 / 명령 및 인수 |
| CreationDate | 시작 시간 |
| ThreadCount / HandleCount | 스레드 / 핸들 수 |
| WorkingSetSize / VirtualSize | 상주 메모리 / 가상 주소 공간 |
| UserModeTime / KernelModeTime | CPU 시간 (100ns 단위) |
| ReadTransferCount / WriteTransferCount | 누적 I/O 바이트 |

### 📌 4. CPU 분석

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name,Id,CPU
Get-Process cl | Select-Object Id,CPU,StartTime
[Environment]::ProcessorCount
Get-CimInstance Win32_Processor |
    Select-Object Name,NumberOfCores,NumberOfLogicalProcessors,MaxClockSpeed
Get-Counter '\Processor(*)\% Processor Time'
Get-Counter '\Processor(_Total)\% Processor Time' -SampleInterval 1 -Continuous
```

- CPU 속성은 누적 CPU 시간(초)이며 현재 사용률이 아니다. 전체 논리 프로세서 기준 사용률:

```powershell
$processId = 30748
$p1 = Get-Process -Id $processId
$c1 = $p1.CPU
$t1 = Get-Date
Start-Sleep -Seconds 2
$p2 = Get-Process -Id $processId
$elapsed = ((Get-Date) - $t1).TotalSeconds
$cpuPercent = 100 * ($p2.CPU - $c1) / ($elapsed * [Environment]::ProcessorCount)
"CPU Usage: {0:F2}%" -f $cpuPercent
```

### 📌 5. 메모리 분석

```powershell
Get-Process | Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name,Id,@{N='Memory(MB)';E={[math]::Round($_.WorkingSet64/1MB,2)}}

Get-Process cl | Select-Object Name,Id,
    @{N='WorkingSet(MB)';E={[math]::Round($_.WorkingSet64/1MB,2)}},
    @{N='Private(MB)';E={[math]::Round($_.PrivateMemorySize64/1MB,2)}},
    @{N='Virtual(MB)';E={[math]::Round($_.VirtualMemorySize64/1MB,2)}},
    @{N='Peak(MB)';E={[math]::Round($_.PeakWorkingSet64/1MB,2)}}

Get-CimInstance Win32_OperatingSystem | Select-Object `
    @{N='Total(GB)';E={[math]::Round($_.TotalVisibleMemorySize/1MB,2)}},
    @{N='Free(GB)';E={[math]::Round($_.FreePhysicalMemory/1MB,2)}}
```

| Property | 의미 |
|---|---|
| WorkingSet64 | 물리 메모리 상주량 |
| PrivateMemorySize64 | 프로세스 전용 메모리 |
| VirtualMemorySize64 | 가상 주소 공간 |
| PeakWorkingSet64 | 최대 상주량 |
| PeakVirtualMemorySize64 | 최대 가상 주소 공간 |
| PagedMemorySize64 | 페이지 가능 메모리 |
| NonpagedSystemMemorySize64 | 페이지 불가능 시스템 메모리 |

Memory Leak 분석 시 PrivateMemorySize64 증가 추세도 확인한다.

### 📌 6. Thread / Handle

```powershell
Get-Process | Select-Object Name,Id,@{N='ThreadCount';E={$_.Threads.Count}}
Get-Process | Sort-Object {$_.Threads.Count} -Descending |
    Select-Object -First 10 Name,Id,@{N='ThreadCount';E={$_.Threads.Count}}
(Get-Process -Id 30748).Threads |
    Select-Object Id,ThreadState,StartTime,TotalProcessorTime,BasePriority
(Get-Process -Id 30748).Threads | Sort-Object TotalProcessorTime -Descending |
    Select-Object -First 10 Id,ThreadState,TotalProcessorTime
Get-Process | Sort-Object HandleCount -Descending | Select-Object -First 10 Name,Id,HandleCount
```

### 📌 7. Parent / Child Process

```powershell
$p = Get-CimInstance Win32_Process -Filter "ProcessId=30748"
Get-CimInstance Win32_Process -Filter "ProcessId=$($p.ParentProcessId)"
Get-CimInstance Win32_Process -Filter "ParentProcessId=30748" |
    Select-Object Name,ProcessId,CommandLine
Get-CimInstance Win32_Process | Select-Object Name,ProcessId,ParentProcessId |
    Sort-Object ParentProcessId
```

### 📌 8. DLL / Module

```powershell
(Get-Process -Id 30748).Modules | Select-Object ModuleName,FileName
(Get-Process -Id 30748).Modules | Select-Object ModuleName,FileName,
    @{N='Version';E={$_.FileVersionInfo.FileVersion}}
(Get-Process NurbsLibGUI).Modules | Where-Object {$_.ModuleName -like '*opencv*'}
(Get-Process NurbsLibGUI).Modules | Where-Object {$_.ModuleName -match 'avcodec|avformat|avutil|swscale|ffmpeg'}
(Get-Process NurbsLibGUI).Modules | Where-Object {$_.ModuleName -match 'vcruntime|msvcp|ucrtbase'}
```

실행 중 로딩된 DLL만 표시된다. 정적 Import 의존성은 VS Developer Command Prompt에서 확인:

```bat
dumpbin /dependents NurbsLibGUI.exe
```

### 📌 9. 실행 시간

```powershell
Get-Process cl | Select-Object Name,Id,StartTime
Get-Process cl | Select-Object Name,Id,StartTime,@{N='Elapsed';E={(Get-Date)-$_.StartTime}}
Get-Process cl -ErrorAction SilentlyContinue | Where-Object {
    ((Get-Date)-$_.StartTime).TotalMinutes -gt 10
} | Select-Object Id,CPU,StartTime
Measure-Command { .\NurbsLibTest.exe }
(Measure-Command { .\NurbsLibTest.exe }).TotalSeconds
```

### 📌 10. I/O

```powershell
Get-CimInstance Win32_Process -Filter "Name='cl.exe'" | Select-Object Name,ProcessId,
    @{N='Read(MB)';E={[math]::Round($_.ReadTransferCount/1MB,2)}},
    @{N='Write(MB)';E={[math]::Round($_.WriteTransferCount/1MB,2)}}
Get-Counter '\Process(cl*)\IO Read Bytes/sec'
Get-Counter '\Process(cl*)\IO Write Bytes/sec'
```

Process I/O는 순수 디스크 I/O와 다를 수 있다.

### 📌 11. Network

```powershell
Get-NetTCPConnection
Get-NetTCPConnection -OwningProcess 30748
Get-NetTCPConnection -LocalPort 8080 | Select-Object LocalAddress,LocalPort,State,OwningProcess
Get-NetTCPConnection -State Listen | Select-Object LocalAddress,LocalPort,OwningProcess,
    @{N='Process';E={(Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName}}
Get-NetUDPEndpoint
```

### 📌 12. 실행 / 종료

```powershell
Start-Process notepad.exe
Start-Process -FilePath '.\NurbsLibTest.exe' -ArgumentList 'blade.bdf out_blade.bdf MeshParams.xml'
Start-Process '.\NurbsLibTest.exe' -Wait
$p = Start-Process '.\NurbsLibTest.exe' -Wait -PassThru
$p.ExitCode
Start-Process powershell.exe -Verb RunAs
Stop-Process -Id 30748
Stop-Process -Id 30748 -Force
taskkill /PID 30748 /T /F
Wait-Process -Id 30748
Wait-Process -Id 30748 -Timeout 60
```

강제 종료 시 불완전한 빌드 파일이 남을 수 있다.

### 📌 13. Priority / Affinity

```powershell
Get-Process cl | Select-Object Id,PriorityClass,BasePriority
$p = Get-Process -Id 30748
$p.PriorityClass = 'AboveNormal'
$p.ProcessorAffinity
$p.ProcessorAffinity = [IntPtr]15
```

Priority: Idle, BelowNormal, Normal, AboveNormal, High, RealTime (일반적으로 사용하지 않음).
Affinity 15 = 0b1111, 논리 프로세서 0~3. 단일 스레드 작업을 병렬화하지는 않는다.

### 📌 14. Crash / 오류

```powershell
Get-WinEvent -FilterHashtable @{LogName='Application';Level=2} -MaxEvents 20 |
    Select-Object TimeCreated,Id,ProviderName,Message
Get-WinEvent -FilterHashtable @{LogName='Application';Id=1000} -MaxEvents 100 |
    Where-Object {$_.Message -match 'NurbsLibGUI.exe'} | Format-List TimeCreated,Message
```

### 📌 15. 빌드 로그

```powershell
Get-ChildItem D:\vcpkg\buildtrees\ffmpeg -Filter *.log -Recurse |
    Sort-Object LastWriteTime -Descending | Select-Object -First 10 Name,Length,LastWriteTime
Get-Content .\build.log -Tail 30
Get-Content .\build.log -Tail 30 -Wait
Select-String -Path .\build.log -Pattern 'error','fatal','failed'
```

### 📌 16. 사용자 정의 함수

### Show-ProcessTree

```powershell
function Show-ProcessTree {
    param([int]$ProcessId,[int]$Depth=0)
    $p = Get-CimInstance Win32_Process -Filter "ProcessId=$ProcessId"
    if (-not $p) { return }
    $indent = '  ' * $Depth
    Write-Host "$indent$($p.Name) [$($p.ProcessId)]"
    $children = Get-CimInstance Win32_Process -Filter "ParentProcessId=$ProcessId"
    foreach ($child in $children) {
        Show-ProcessTree -ProcessId $child.ProcessId -Depth ($Depth+1)
    }
}
Show-ProcessTree -ProcessId (Get-Process vcpkg | Select-Object -First 1).Id
```

### Get-ProcessDetail

```powershell
function Get-ProcessDetail {
    param([Parameter(Mandatory=$true)][string]$Name)
    Get-Process -Name $Name -ErrorAction SilentlyContinue | ForEach-Object {
        $p = $_
        $cim = Get-CimInstance Win32_Process -Filter "ProcessId=$($p.Id)"
        [PSCustomObject]@{
            Name = $p.ProcessName
            PID = $p.Id
            ParentPID = $cim.ParentProcessId
            CPUSeconds = $p.CPU
            StartTime = $p.StartTime
            Elapsed = (Get-Date)-$p.StartTime
            Threads = $p.Threads.Count
            Handles = $p.HandleCount
            WorkingSetMB = [math]::Round($p.WorkingSet64/1MB,2)
            PrivateMB = [math]::Round($p.PrivateMemorySize64/1MB,2)
            PeakMemoryMB = [math]::Round($p.PeakWorkingSet64/1MB,2)
            Priority = $p.PriorityClass
            Path = $cim.ExecutablePath
            CommandLine = $cim.CommandLine
        }
    } | Format-List
}
Get-ProcessDetail cl
Get-ProcessDetail cmake
Get-ProcessDetail NurbsLibGUI
```

### Watch-Process

```powershell
function Watch-Process {
    param([Parameter(Mandatory=$true)][int]$ProcessId,[int]$Interval=2)
    $cores = [Environment]::ProcessorCount
    while ($true) {
        $p1 = Get-Process -Id $ProcessId -ErrorAction SilentlyContinue
        if (-not $p1) { Write-Host 'Process terminated.'; break }
        $c1 = $p1.CPU
        $start = $p1.StartTime
        $t1 = Get-Date
        Start-Sleep -Seconds $Interval
        $p2 = Get-Process -Id $ProcessId -ErrorAction SilentlyContinue
        if (-not $p2 -or $start -ne $p2.StartTime) {
            Write-Host 'Process terminated or replaced.'; break
        }
        $t2 = Get-Date
        $cpu = 100 * ($p2.CPU-$c1) / (($t2-$t1).TotalSeconds*$cores)
        Write-Host ('{0:HH:mm:ss} PID={1} CPU={2:F2}% RAM={3:F1}MB Private={4:F1}MB Threads={5} Handles={6}' -f `
            $t2,$ProcessId,$cpu,($p2.WorkingSet64/1MB),($p2.PrivateMemorySize64/1MB),$p2.Threads.Count,$p2.HandleCount)
    }
}
Watch-Process -ProcessId 30748 -Interval 2
```

Ctrl+C로 감시 종료.

### 📌 17. Profile 자동 등록

```powershell
$PROFILE
if (-not (Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
notepad $PROFILE
# 위 세 함수를 저장한 후 다시 로딩
. $PROFILE
```

### 📌 18. Cheat Sheet

| 목적 | 명령 |
|---|---|
| Process 조회 | `Get-Process cl` |
| 상세 정보 | `Get-ProcessDetail cl` |
| 실시간 감시 | `Watch-Process -ProcessId 30748` |
| Process Tree | `Show-ProcessTree -ProcessId 30748` |
| DLL | `(Get-Process cl).Modules` |
| Thread | `(Get-Process cl).Threads` |
| 실행 시간 | `Measure-Command {...}` |
| 로그 감시 | `Get-Content build.log -Tail 20 -Wait` |

일부 정보는 관리자 권한이 필요하다. 한글 Windows의 성능 카운터 이름은 지역화될 수 있다.

```powershell
Get-Counter -ListSet * | Select-Object CounterSetName
```

위 명령 및 함수는 실제 Windows 환경에서 실행 검증하지 않았다. PID는 실제 대상에 맞게 변경한다.

---
