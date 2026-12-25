# 서버 문단속

새 리눅스 서버에 아무나 들어오지 못하게 하고, 역할마다 할 수 있는 일을 나눈 뒤, 애플리케이션을 일반 계정으로 실행한 기록입니다.

- **수행 내역서:** [docs/worklog.md](docs/worklog.md) — 작업 순서, 되돌리기 절차, 점검표, 실행 출력 원문
- **보너스:** [docs/bonus.md](docs/bonus.md) — 방화벽 규칙과 접근 제어 목록을 되돌렸다가 다시 적용
- **환경:** Ubuntu 24.04, x86_64. 네트워크가 분리된 실습용 서버와, 거기에 접속하는 바깥 PC 역할의 환경을 따로 두었습니다.

## 결과 한눈에 보기

| 층 | 설정 | 막는 것 | 실제로 확인한 결과 |
|---|---|---|---|
| 접속 | SSH 20022, `PermitRootLogin no` | root 원격 로그인 | `root@10.10.0.2: Permission denied` |
| 네트워크 | UFW 기본 거부, 20022와 15034만 허용 | 나머지 모든 포트 | 8080은 서버 안에서 200, 바깥에서 시간 초과 |
| 계정 | `agent-admin`, `agent-dev`, `agent-test`와 그룹 2개 | 역할 밖의 일 | `sudo ufw disable`은 거부, `ufw status`만 허용 |
| 파일 | 디렉토리별 그룹 권한과 접근 제어 목록 | 테스터의 쓰기, 핵심 그룹 밖의 키 읽기 | `Permission denied` |
| 실행 | `agent-admin`으로 앱 실행 | 앱이 뚫렸을 때의 피해 범위 | root 실행은 거부, 일반 계정은 `Agent READY` |

## 디렉토리와 권한

| 경로 | 소유자:그룹 | 권한 | 읽기 | 쓰기 |
|---|---|---|---|---|
| `/home/agent-admin/agent-app` | agent-admin:agent-core | 751 | admin, dev | admin |
| `…/upload_files` | agent-admin:agent-common | 2770 + 접근 제어 목록 | 셋 모두 | admin, dev |
| `…/api_keys` | agent-admin:agent-core | 2770 | admin, dev | admin, dev |
| `…/api_keys/secret.key` | agent-admin:agent-core | 640 | admin, dev | admin |
| `/var/log/agent-app` | agent-admin:agent-core | 2770 | admin, dev | admin, dev |

## 설계 이유

**왜 한 층이 아니라 여러 층인가?** 한 층은 실수나 결함으로 뚫릴 수 있습니다. 방화벽 규칙을 잘못 지워도 root 로그인은 막혀 있고, 누가 앱을 통해 들어와도 `agent-admin`의 권한에 갇힙니다.

**왜 SSH 포트를 바꾸기 전에 방화벽 규칙부터 넣었나?** 순서를 뒤집으면 방화벽을 켜는 순간 새 포트가 막혀 스스로 갇힙니다. 허용 규칙을 넣고 → 포트를 바꾸고 → 옛 접속을 둔 채 새 접속을 확인하고 → 방화벽을 켜는 차례면, 어느 단계에서 틀려도 돌아올 길이 남습니다.

**왜 sudo 규칙에 전체 경로와 인자까지 적었나?** `/usr/sbin/ufw`까지만 적으면 `ufw disable`도 됩니다. `ufw`처럼 이름만 적는 것은 sudoers가 받지 않습니다. 인자까지 적으면 정확히 그 명령만 됩니다.

**왜 접근 제어 목록이 필요했나?** `agent-test`도 `agent-common`의 구성원이라 그룹 권한만으로는 "같은 그룹에서 이 계정만 읽기"를 표현할 수 없습니다. 테스터를 다른 그룹으로 빼는 방법도 있지만, 공용 그룹에 셋이 모두 있어야 한다는 요구와 어긋납니다.

**기본 접근 제어 목록은 왜 따로 넣었나?** 디렉토리에 건 제한은 그 디렉토리에만 적용됩니다. `default:` 줄이 있어야 앞으로 만들 파일에도 저절로 붙습니다.

**조건이 바뀌면 무엇을 고치나?**

| 바뀐 조건 | 고칠 곳 |
|---|---|
| 앱 포트를 16000으로 | `/etc/profile.d/agent-env.sh`, UFW 규칙(새 포트 허용 → 옛 포트 삭제) |
| 개발자가 한 명 더 옴 | 계정을 만들어 두 그룹에 넣으면 끝. 디렉토리 권한은 그대로 |
| 테스터가 여러 명이 됨 | 계정마다 줄을 더하는 대신 `agent-qa` 그룹을 만들어 `g:agent-qa:r-x`로 한 줄 |
| 특정 사무실에서만 접속 | `ufw allow from 203.0.113.0/24 to any port 20022 proto tcp`로 바꾸고 전체 허용은 삭제 |
| 서버가 수십 대 | 손으로 하지 않고 설정 관리 도구(Ansible 등)로 같은 상태를 적용 |

## 키 값에 대하여

이 저장소에는 키 값, 키 파일, 암호가 없습니다. 키는 화면에 보이지 않게 입력받아 `$AGENT_KEY_PATH/secret.key`에 저장했고, 문서에는 경로와 글자 수만 남겼습니다.
