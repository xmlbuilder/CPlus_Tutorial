## 📘 Linux Port 확인 (Red Hat / CentOS)

### 📌 1. 개요

- RHEL(Red Hat Enterprise Linux), CentOS, CentOS Stream, Rocky Linux, AlmaLinux는 대부분 동일한 포트 확인 명령어를 사용한다.

- 포트 확인 시 다음 세 가지를 구분해야 한다.
  - 현재 프로그램이 사용 중인 포트
  - 방화벽에서 접속을 허용한 포트
  - 새로운 프로그램에서 사용할 수 있는 미사용 포트

### 📌 2. 현재 사용 중인 포트 확인
- 일반 사용자 권한으로 실행 가능하며 `sudo`는 필요하지 않다.

```bash
ss -tuln
```

- 프로세스 이름과 PID까지 확인:

```bash
ss -tulnp
```

- 다른 사용자의 프로세스 정보까지 확인하려면 관리자 권한이 필요할 수 있다.

```bash
sudo ss -tulnp
```

| 옵션 | 설명 |
|---|---|
| `-t` | TCP |
| `-u` | UDP |
| `-l` | Listening 또는 수신 대기 소켓 |
| `-n` | 포트 번호를 숫자로 표시 |
| `-p` | 프로세스 정보 표시 |
| `-a` | 모든 소켓 표시 |
| `-H` | 헤더 제외 |

- 출력 예시:

```text
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:Port
tcp   LISTEN 0      128    0.0.0.0:22        0.0.0.0:*
tcp   LISTEN 0      128    0.0.0.0:8080      0.0.0.0:*
tcp   LISTEN 0      128    127.0.0.1:3306    0.0.0.0:*
```

- `0.0.0.0`: 모든 IPv4 인터페이스에서 수신
- `127.0.0.1`: 로컬 접속만 가능
- `[::]`: 모든 IPv6 인터페이스에서 수신 (IPv4 수신 여부는 설정에 따라 다름)

- 구형 시스템에서는 `netstat`도 사용 가능하다(net-tools 설치 필요).

```bash
netstat -tuln
netstat -tulnp
```

### 📌 3. 연결된 소켓을 포함한 전체 TCP/UDP 확인

```bash
ss -atun
```

- 연결된 소켓 등 비수신대기 소켓 위주로 확인:

```bash
ss -tun
```

### 📌 4. 사용 중인 포트 번호만 추출

- TCP 수신 대기 포트:

```bash
ss -H -ltn | awk '{print $4}' | awk -F: '{print $NF}' | sort -nu
```

TCP/UDP 수신 대기 포트 통합 목록:

```bash
ss -H -tuln | awk '{print $5}' | awk -F: '{print $NF}' | sort -nu
```

전체 TCP/UDP 소켓의 로컬 포트 목록:

```bash
ss -H -atun | awk '{print $5}' | awk -F: '{print $NF}' | grep -E '^[0-9]+$' | sort -nu
```

### 📌 5. 사용 가능한 미사용 TCP 포트 후보 추출

- 예: 8000~9000 범위에서 현재 TCP 소켓 목록에 나타나지 않는 로컬 포트 출력.

```bash
ss -H -atn | awk '{print $4}' | awk -F: '{print $NF}' |
awk '
{
    used[$1] = 1
}
END {
    for (p = 8000; p <= 9000; p++)
        if (!(p in used))
            print p
}'
```

- 파일로 저장하려면 마지막 줄을 다음과 같이 변경한다.

```bash
}' > available_ports.txt
```

- 주의 사항:
  - TCP와 UDP의 포트 사용 여부는 별개이다.
  - 일반적으로 1024 미만 포트의 bind에는 추가 권한이 필요하다(시스템 설정에 따라 다름).
  - 위 목록은 조회 시점의 후보이며, 실제 bind() 성공을 보장하지 않는다.
  - 다른 프로세스가 조회 직후 해당 포트를 사용할 수 있다.
  - 방화벽 및 SELinux 정책은 별도로 확인해야 한다.

### 📌 6. 방화벽에서 허용된 포트 확인

- firewalld가 설치되어 실행 중인 시스템 기준이다.

```bash
firewall-cmd --list-ports       # 기본 Zone의 명시적 허용 포트
firewall-cmd --list-services    # 기본 Zone의 허용 서비스
firewall-cmd --list-all         # 기본 Zone의 전체 설정
firewall-cmd --get-active-zones # 활성 Zone 확인
firewall-cmd --list-all-zones   # 모든 Zone 설정 확인
```

- 특정 활성 Zone 확인(예: public):

```bash
firewall-cmd --zone=public --list-all
```

- 일반 사용자로 조회할 수 있는지는 시스템 권한 정책에 따라 다르다.
- 권한 오류가 발생하면 관리자에게 조회를 요청하거나 허용된 경우 `sudo`를 사용한다.
- `--list-ports`에는 서비스 이름으로 허용된 포트가 포함되지 않으므로 `--list-services`도 확인한다.
-  Rich rule, 정책, 별도 방화벽 등도 실제 접속 가능 여부에 영향을 준다.

### 📌 7. 일반 사용자 권한 확인 범위

| 항목 | 일반 사용자 |
|---|---|
| TCP Listening 포트 | 가능 |
| UDP 수신 대기 포트 | 가능 |
| TCP 연결 상태 | 가능 |
| 자신의 프로세스 정보 | 가능 |
| 다른 사용자의 프로세스 정보 | 제한적 |
| 미사용 포트 후보 | 가능 |
| 방화벽 설정 조회 | 권한 정책에 따라 가능 |
| 방화벽 설정 변경 | 일반적으로 불가능 |

- 조회 결과는 현재 네트워크 네임스페이스 및 시스템 보안 정책의 영향을 받는다.

### 📌 8. 버전별 명령어

| 명령어 | RHEL/CentOS 6 | RHEL/CentOS 7 | RHEL 8/9 및 대응 CentOS 계열 |
|---|---|---|---|
| `ss` | 가능 | 가능 | 가능 |
| `netstat` | 가능 | 설치 시 가능 | 설치 시 가능 |
| `firewall-cmd` | 기본 미지원 | 가능 | 가능 |
| `iptables` | 기본 방화벽 | 사용 가능 | 호환 도구 등으로 사용 가능 |
| `nft` | 기본 미지원 | 기본 방화벽 아님 | 사용 가능 |

- 실제 설치 패키지와 방화벽 구성에 따라 차이가 있다.

### 📌 9. 핵심 명령어 요약

```bash
ss -tuln                       # 일반 사용자: 수신 대기 포트
ss -tulnp                      # 프로세스 정보 포함
ss -atun                       # 전체 TCP/UDP 소켓
firewall-cmd --get-active-zones # 활성 방화벽 Zone
firewall-cmd --list-all-zones   # 방화벽 설정
```

- 새로운 서버 프로그램을 구동할 경우 **미사용 포트이면서 접속이 허용된 포트**를 선택해야 한다.
- 최종적으로 프로그램의 bind() 성공 여부와 외부 클라이언트의 접속 여부를 확인한다.
- 사내 네트워크의 별도 방화벽은 서버 내부 명령만으로 확인할 수 없다.

---

