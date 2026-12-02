## 📘 Windows TCP/IP 네트워크 점검

> NurbsLib TCP Server / Client 연결 테스트 및 장애 분석용 PowerShell 명령 정리

### 📌 1. 테스트 환경

| 항목 | Server | Client |
|---|---|---|
| Wi-Fi IP | 192.168.0.114 | 192.168.0.200 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| Gateway | 192.168.0.1 | 192.168.0.1 |
| TCP Port | 19000 | 자동 할당 |

- IP와 Port는 실제 환경에 맞게 변경한다. 아래 명령은 Windows PowerShell 5.1 기준이다.

### 📌 2. IP 및 네트워크 인터페이스 확인

```powershell
ipconfig
ipconfig /all
Get-NetIPAddress -AddressFamily IPv4
Get-NetAdapter
Get-NetIPConfiguration
```
- `ipconfig /all`에서 IPv4 Address, Subnet Mask, Default Gateway, DHCP, DNS 및 VPN 가상 어댑터를 확인한다.
- 두 장비가 같은 Wi-Fi에 연결되어 있어도 VPN 또는 AP 격리 정책으로 통신이 실패할 수 있다.

### 📌 3. Server Port LISTEN 확인

- Server 프로그램에서 TCP/IP Enable을 ON으로 설정한 후 실행한다.

```powershell
netstat -ano | findstr :19000
Get-NetTCPConnection -LocalPort 19000 -State Listen
```

- 실제 테스트 결과:

```text
TCP    0.0.0.0:19000    0.0.0.0:0    LISTENING    9700
```

- `0.0.0.0:19000`: 모든 로컬 IPv4 주소에서 수신 대기.
- `127.0.0.1:19000`: 로컬 장비에서만 접근 가능.
- `LISTENING`: Server가 연결을 기다리는 상태.
- `9700`: 당시 프로세스 PID (실행마다 달라질 수 있음).

```powershell
Get-Process -Id 9700
```

- LISTEN 상태는 방화벽이나 원격 연결 성공까지 보장하지 않는다.

### 📌 4. Windows Firewall Port 허용

- **Server 장비에서 관리자 권한 PowerShell로 실행한다. 회사 보안 정책상 허용된 경우에만 변경한다.**

```powershell
New-NetFirewallRule -DisplayName "NurbsLib TCP 19000" `
    -Direction Inbound -Protocol TCP -LocalPort 19000 `
    -RemoteAddress LocalSubnet -Action Allow
```
- LocalSubnet은 로컬 서브넷 범위로 제한한다.
- 위 명령은 기본적으로 모든 프로필에 적용된다. 필요한 프로필만 허용하려면 생성 시 `-Profile Private` 등을 지정한다.

#### 🔹 등록 상태 및 Port 확인

```powershell
Get-NetFirewallRule -DisplayName "NurbsLib TCP 19000"
Get-NetFirewallRule -DisplayName "NurbsLib TCP 19000" | Get-NetFirewallPortFilter
Get-NetFirewallRule -DisplayName "NurbsLib TCP 19000" | Get-NetFirewallAddressFilter
Get-NetFirewallRule -PolicyStore ActiveStore -DisplayName "NurbsLib TCP 19000"
Get-NetConnectionProfile
Get-NetFirewallProfile
```

- 확인 항목: Enabled=True, Direction=Inbound, Action=Allow, Protocol=TCP, LocalPort=19000.
- PersistentStore에 등록된 규칙의 EnforcementStatus가 NotApplicable이라고 해서 실제 적용 여부를 단정할 수 없다.
- 그룹 정책 및 차단 규칙도 영향을 줄 수 있다.

#### 🔹 규칙 비활성화 / 재활성화 / 삭제

```powershell
Disable-NetFirewallRule -DisplayName "NurbsLib TCP 19000"
Enable-NetFirewallRule -DisplayName "NurbsLib TCP 19000"
Remove-NetFirewallRule -DisplayName "NurbsLib TCP 19000"
```

- 방화벽 전체를 끄거나 공유기 Port Forwarding을 설정할 필요는 없다.

### 📌 5. TCP 연결 확인

#### 🔹 Server 자체 테스트

```powershell
Test-NetConnection 127.0.0.1 -Port 19000
Test-NetConnection 192.168.0.114 -Port 19000
```

#### 🔹 Client에서 원격 테스트

```powershell
ping 192.168.0.114
Test-NetConnection 192.168.0.114 -Port 19000
Test-NetConnection 192.168.0.114 -Port 19000 -InformationLevel Detailed
```

- 정상 연결 시 `TcpTestSucceeded : True`. InterfaceAlias와 SourceAddress를 함께 확인한다.
- Ping은 ICMP이므로 실패하더라도 TCP 연결은 성공할 수 있다.
- TCP 테스트 성공은 애플리케이션 메시지나 파일 저장 성공을 보장하지 않는다.

- 파일 공유가 이미 설정된 경우 보조 확인:

```powershell
Test-NetConnection 192.168.0.114 -Port 445
```

- 탐색기 주소창: `\\192.168.0.114`.
- SMB 실패만으로 TCP 19000의 실패를 단정하지 않는다.

### 📌 6. Routing Table 및 VPN 확인

```powershell
route print -4
Find-NetRoute -RemoteIPAddress 192.168.0.114
Get-NetRoute -AddressFamily IPv4
Get-NetIPInterface -AddressFamily IPv4 | Sort-Object InterfaceMetric | Format-Table InterfaceIndex, InterfaceAlias, InterfaceMetric
```


- Windows는 목적지에 가장 구체적으로 일치하는 Prefix를 우선하고, 같은 Prefix 길이에서는 일반적으로 RouteMetric과 InterfaceMetric을 합한 비용이 작은 경로를 선택한다.
- `route print`의 Metric은 해당 경로의 합산 비용으로 표시된다.

#### 🔹 실제 VPN 충돌 사례

| 항목 | Wi-Fi | VPN (tgsvpn driver 1.0) |
|---|---|---|
| InterfaceIndex | 13 | 16 |
| Interface IP | 192.168.0.200 | 172.16.0.2 |
| Destination | 192.168.0.0/24 | 192.168.0.0/24 |
| Gateway | On-link | 172.16.0.1 |
| Metric | 291 | 25 |

- 동일한 /24 경로에서 VPN Metric이 더 작아 Server IP 192.168.0.114로 향하는 트래픽이 VPN 쪽으로 선택되었다.
- 실패 당시 Test-NetConnection에서 InterfaceAlias는 이더넷 2, SourceAddress는 172.16.0.2였다.
- VPN 연결을 잠시 종료한 후 Windows 간 실제 TCP 메시지 sequence 1~9 수신에 성공했다.
- 이는 Subnet Overlap에 의한 Routing 충돌을 확인한 사례다. VPN의 추가적인 보안 차단 정책은 확인하지 않았다.

#### 🔹 검토 내용

- 회사 승인하에 Split Tunneling / Allow Local LAN Access 설정 검토.
- 관리 권한이 있는 로컬 공유기의 IP 대역 변경 검토 (예: 192.168.50.0/24). 회사 대역과 겹치지 않는지 확인 필요.
- Static Route 및 Metric 변경은 회사 정책 확인 후 관리자와 협의.
- C++ Socket Bind는 송신 IP 지정 기능이며 Routing 및 VPN 보안 정책을 우회한다고 보장할 수 없다.
- 업체마다 보안 정책이 다르므로 현재 NurbsLib TCP Core에는 VPN 대응 기능을 추가하지 않는다.

### 📌 7. 장애 점검 순서

1. Server / Client의 IP 및 Subnet 확인 (`ipconfig /all`).
2. Server 실행 및 Port LISTEN 확인 (`netstat -ano`).
3. Server 자체 TCP 연결 확인 (`Test-NetConnection`).
4. Server Firewall 규칙 및 활성 프로필 확인.
5. Client에서 원격 TCP 연결 확인.
6. 실패 시 InterfaceAlias / SourceAddress 확인.
7. `route print -4`, `Find-NetRoute`로 VPN 및 경로 충돌 확인.
8. 정책상 허용될 경우 VPN 연결 전후 비교.
9. 실제 TcpClient 메시지 및 파일 전송 테스트.

### 📌 8. 참고: 파일 전송 검증

```powershell
Get-FileHash "원본경로\d3plot" -Algorithm SHA256
Get-FileHash "수신경로\d3plot" -Algorithm SHA256
```
- Hash가 동일하면 파일 내용의 동일성을 강하게 확인할 수 있다.
- 탐색기 표시 크기 또는 TCP 연결 성공만으로 Binary 동일성을 확정하지 않는다.

### 📌 9. 보안 및 적용 범위

- 현재 TCP 모듈에는 인증과 암호화가 구현되지 않았다.
- 신뢰할 수 있고 승인된 내부 네트워크에서 테스트한다.
- 인터넷에 직접 Port를 노출하지 않는다.
- 회사 VPN, 방화벽, 네트워크 정책을 임의 변경하지 않는다.
- 이 문서는 실제 Windows 간 TCP 테스트 과정과 일반적인 추가 점검 명령을 정리한 것이다.
- 모든 추가 명령을 실제 장비에서 실행 검증한 것은 아니다.

---

