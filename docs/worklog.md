# 서버 문단속 수행 내역서

Ubuntu 24.04 실습 서버에서 실행한 출력 원문입니다. 줄 앞의 이름이 명령을 실행한 곳입니다.

- `learner$` — 실습 서버 안. sudo를 쓸 수 있는 일반 계정이고, 역할 그룹에는 속하지 않습니다.
- `pc$` — 바깥 PC. 실습 서버(10.10.0.2)에 네트워크로 접속합니다.

## 0. 작업 순서

실제로 수행한 차례입니다. 앞 단계가 뒤 단계의 안전장치가 되도록 순서를 정했습니다.

1. 되돌리기 절차를 적고 설정 파일을 백업한다
2. 방화벽 **허용 규칙**에 20022와 15034를 넣는다 (아직 켜지 않음)
3. SSH 포트를 20022로 바꾸고 root 원격 로그인을 막는다
4. 쓰던 접속을 닫지 않은 채 20022로 새 접속이 되는지 확인한다
5. 방화벽을 켠다
6. 계정과 그룹, sudoers 규칙을 만든다
7. 디렉토리 권한을 나눈다
8. 환경 변수와 키 파일을 만든다
9. 애플리케이션을 일반 계정으로 실행한다
10. 점검표로 확인하고, 되돌리기를 실제로 연습한다 ([bonus.md](bonus.md))

## 1. 되돌리기 절차 (설정을 바꾸기 전에 작성)

접속이 끊기면 SSH로는 고칠 수 없으므로, 서버 콘솔(컨테이너는 `docker exec`)로 들어가 실행합니다.

| 잘못된 것 | 되돌리는 명령 |
|---|---|
| SSH 설정 | `sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config && sudo sshd -t && sudo pkill -o -x sshd; sudo /usr/sbin/sshd` |
| 방화벽 때문에 접속이 안 됨 | `sudo ufw disable` |
| 방화벽 규칙 하나 | `sudo ufw delete allow 20022/tcp`, `sudo ufw delete allow 15034/tcp` |
| 접근 제어 목록 | `sudo setfacl -x u:agent-test -x d:u:agent-test $AGENT_HOME/upload_files` |
| sudoers 규칙 | `sudo rm /etc/sudoers.d/agent-admin` |

```text
learner$ sudo cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
learner$ ls -l /etc/ssh/sshd_config*
-rw-r--r-- 1 root root 3517 Oct  9 02:19 /etc/ssh/sshd_config
-rw-r--r-- 1 root root 3517 Oct  9 02:19 /etc/ssh/sshd_config.bak

/etc/ssh/sshd_config.d:
total 0
```

## 2. 점검표

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| SSH 포트 설정값 | `sudo sshd -T \| grep ^port` | 통과. `port 20022` |
| SSH 실제 리슨 | `ss -tlnH \| grep 20022` | 통과. `0.0.0.0:20022` |
| 옛 포트가 닫힘 | `ss -tlnH \| grep ':22 '` | 통과. 출력 없음 |
| root 원격 로그인 차단 | `sudo sshd -T \| grep ^permitrootlogin`, 바깥에서 `ssh root@서버` | 통과. `no`, `Permission denied` |
| 방화벽 켜짐 | `sudo ufw status verbose` | 통과. `active`, 들어오는 연결은 기본 거부 |
| 허용 포트 2개뿐 | `sudo ufw status verbose` | 통과. 20022/tcp, 15034/tcp |
| 계정 3개와 그룹 2개 | `id agent-admin` 등 | 통과. `agent-core`에 admin과 dev만 |
| sudo는 `ufw status`만 | `sudo visudo -cf`, `sudo -u agent-admin sudo -n …` | 통과. 다른 명령은 거부 |
| 공용 디렉토리 접근 | `sudo -u agent-dev`, `sudo -u agent-test`로 읽기·쓰기 | 통과. dev는 쓰기까지, test는 읽기만 |
| 접근 제어 목록 | `getfacl $AGENT_HOME/upload_files` | 통과. `user:agent-test:r-x`, 기본 목록도 있음 |
| 키와 로그 디렉토리 제한 | `sudo ls -ld`, `sudo -u agent-test cat`·`touch` | 통과. 핵심 그룹 밖은 거부 |
| 환경 변수 4종 | 새 셸에서 `env \| grep AGENT_` | 통과. 모두 절대 경로 |
| 실행 점검 5단계 | `cat /tmp/agent-app.log` | 통과. `Agent READY` |
| 프로세스 2개 | `ps -u agent-admin` | 통과. 본 프로세스와 작업 프로세스 |
| 앱 포트 리슨 | `ss -tlnH \| grep 15034` | 통과. `0.0.0.0:15034` |

근거가 되는 출력은 아래 3~8에 항목별로 있습니다.

## 3. SSH 접속 보안 (요구사항 1)

바꾸기 전의 상태입니다. 22번이 열려 있고 root로 바로 들어올 수 있습니다.

```text
learner$ ss -tlnH | cat
LISTEN 0      128    0.0.0.0:22 0.0.0.0:*
learner$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 22
permitrootlogin without-password
```

```text
pc$ ssh -p 22 root@10.10.0.2 whoami
root
```

포트를 바꾸기 전에 방화벽 허용 규칙부터 넣었습니다. 아직 켜지는 않았습니다.

```text
learner$ sudo ufw allow 20022/tcp
Rules updated
learner$ sudo ufw allow 15034/tcp
Rules updated
learner$ sudo ufw status
Status: inactive
```

바깥 PC에서 옛 포트로 접속해 둔 채 설정을 바꿨습니다.

```text
pc$ ssh -f -p 22 learner@10.10.0.2 "sleep 600" > /dev/null 2>&1
```

```text
learner$ sudo sed -i 's/^#Port 22$/Port 20022/; s/^#PermitRootLogin .*/PermitRootLogin no/' /etc/ssh/sshd_config
learner$ diff /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
23c23
< #Port 22
---
> Port 20022
42c42
< #PermitRootLogin prohibit-password
---
> PermitRootLogin no
learner$ sudo sshd -t && echo "문법 이상 없음"
문법 이상 없음
learner$ sudo pkill -o -x sshd; sleep 1; sudo /usr/sbin/sshd
learner$ ss -tlnH | cat
LISTEN 0      128    0.0.0.0:20022 0.0.0.0:*
learner$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 20022
permitrootlogin no
learner$ ss -tnH state established | grep ":22 "
0      0      10.10.0.2:22 10.10.0.1:34152
```

설정값(`sshd -T`)과 실제 리슨(`ss`)이 모두 20022입니다. 둘을 따로 본 이유는, 파일만 고치고 다시 시작하지 않으면 값은 바뀌었는데 옛 포트로 듣고 있을 수 있기 때문입니다. 마지막 줄처럼 옛 접속은 살아 있어서, 새 접속이 실패해도 이 접속으로 되돌릴 수 있습니다.

바깥에서 새로 접속해 봤습니다.

```text
pc$ ssh -p 20022 learner@10.10.0.2 whoami
learner
pc$ ssh -p 20022 root@10.10.0.2 whoami
root@10.10.0.2: Permission denied (publickey,password).
pc$ ssh -p 22 learner@10.10.0.2 whoami
ssh: connect to host 10.10.0.2 port 22: Connection refused
```

일반 계정은 새 포트로 들어가고, 조금 전까지 되던 root는 같은 열쇠로도 거부됩니다. 22번은 듣는 프로그램이 없어 연결되지 않습니다.

**왜 기본 보안인가**

- **root 차단:** 인터넷에 열린 서버에는 흔한 이름과 암호를 차례로 넣어 보는 무차별 대입 공격이 계속 들어옵니다. `root`는 어느 서버에나 있어 공격자가 이름을 맞힐 필요가 없고, 뚫리면 곧 전체 권한입니다. 막아 두면 일반 계정의 이름을 알아내고, 들어온 뒤에 다시 관리자 권한을 얻어야 합니다. 누가 로그인해 무엇을 sudo로 했는지 기록도 남습니다.
- **포트 변경:** 22번만 훑는 자동 공격이 닿지 않아 로그가 조용해집니다. 다만 포트를 모두 훑으면 찾을 수 있으므로 **숨기는 것일 뿐 막는 것이 아닙니다.** 진짜 방어는 root 차단, 열쇠(공개 키) 로그인, 방화벽입니다.

## 4. 방화벽 정책 (요구사항 2)

```text
learner$ sudo ufw --force enable
Firewall is active and enabled on system startup
learner$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW IN    Anywhere                  
15034/tcp                  ALLOW IN    Anywhere                  
```

허용한 포트가 정말 둘뿐인지, 규칙에 없는 8080번을 일부러 열어 확인했습니다.

```text
learner$ (python3 -m http.server 8080 --directory /srv > /dev/null 2>&1 &); sleep 1
learner$ ss -tlnH | grep 8080
LISTEN 0      5      0.0.0.0:8080  0.0.0.0:*
learner$ curl -s -o /dev/null -w "서버 안에서 8080: %{http_code}\n" http://localhost:8080/
서버 안에서 8080: 200
```

```text
pc$ curl -s -m 4 -o /dev/null http://10.10.0.2:8080/; echo "바깥에서 8080: curl 종료 코드 $?"
바깥에서 8080: curl 종료 코드 28
pc$ ssh -p 20022 learner@10.10.0.2 echo "20022 접속됨"
20022 접속됨
```

```text
learner$ pkill -f "http.server 8080"
```

서버 안에서는 열려 있는데 바깥에서는 시간 초과(28)가 납니다. 프로그램이 포트를 열어도 방화벽이 막는다는 뜻입니다.

**UFW를 고른 이유**

| | UFW | firewalld |
|---|---|---|
| 우분투에서 | 공식 저장소의 기본 도구 | 따로 설치 |
| 실행 방식 | 규칙을 넣고 끝나는 명령 | 계속 떠 있는 서비스. systemd와 D-Bus가 필요 |
| 이 실습에서 | systemd가 없는 환경에서도 동작 | 서비스가 서지 않음 |
| 맞는 곳 | 서버 한 대에 포트 몇 개 | 네트워크마다 다른 규칙(zone)이 필요한 곳 |

포트 두 개만 열면 되므로 규칙이 한 줄씩 읽히는 UFW로 충분합니다. 고르지 않은 firewalld는 설치하지 않았습니다.

**허용할 것만 적는 방식을 쓴 이유:** "위험한 포트를 막기"는 하나만 빠뜨려도 구멍이 납니다. "모두 막고 필요한 것만 열기"는 빠뜨리면 불편할 뿐입니다. 앞으로 어떤 프로그램이 포트를 열어도 저절로 막힙니다.

**켜기 전에 규칙을 넣은 이유:** 켜는 순간 기본 거부가 적용됩니다. 20022가 허용되어 있지 않으면 내 접속까지 막혀 콘솔로만 들어갈 수 있습니다.

## 5. 역할 계정과 그룹 (요구사항 3)

```text
learner$ sudo groupadd agent-common
learner$ sudo groupadd agent-core
learner$ sudo useradd -m -s /bin/bash -G agent-common,agent-core agent-admin
learner$ sudo useradd -m -s /bin/bash -G agent-common,agent-core agent-dev
learner$ sudo useradd -m -s /bin/bash -G agent-common agent-test
learner$ id agent-admin; id agent-dev; id agent-test
uid=30034(agent-admin) gid=30036(agent-admin) groups=30036(agent-admin),30034(agent-common),30035(agent-core)
uid=30035(agent-dev) gid=30037(agent-dev) groups=30037(agent-dev),30034(agent-common),30035(agent-core)
uid=30036(agent-test) gid=30038(agent-test) groups=30038(agent-test),30034(agent-common)
learner$ getent group agent-common agent-core
agent-common:x:30034:agent-admin,agent-dev,agent-test
agent-core:x:30035:agent-admin,agent-dev
```

`agent-admin`이 `agent-core`에 속하고, `agent-test`는 `agent-common`에만 속합니다.

`agent-admin`이 암호 없이 `sudo ufw status`만 실행하도록 규칙 한 줄을 넣었습니다. 임시 파일에서 문법을 확인한 뒤 옮겼습니다. 잘못된 sudoers 파일이 들어가면 sudo 전체가 멈출 수 있기 때문입니다.

```text
learner$ echo 'agent-admin ALL=(root) NOPASSWD: /usr/sbin/ufw status' > /tmp/agent-admin.sudoers
learner$ sudo visudo -cf /tmp/agent-admin.sudoers
/tmp/agent-admin.sudoers: parsed OK
learner$ sudo install -o root -g root -m 440 /tmp/agent-admin.sudoers /etc/sudoers.d/agent-admin
learner$ sudo visudo -cf /etc/sudoers.d/agent-admin
/etc/sudoers.d/agent-admin: parsed OK
learner$ sudo -u agent-admin sudo -n ufw status | head -1
Status: active
learner$ sudo -u agent-admin sudo -n ufw disable
sudo: a password is required
learner$ sudo -u agent-admin sudo -n ufw status verbose
sudo: a password is required
learner$ sudo -u agent-dev sudo -n ufw status
sudo: a password is required
```

상태 보기만 되고, 방화벽을 끄는 것은 물론 `status verbose`처럼 글자가 하나라도 다른 명령은 거부됩니다.

## 6. 디렉토리 권한 분리 (요구사항 4)

기준 디렉토리는 `/home/agent-admin/agent-app`입니다. 홈 디렉토리의 기본 권한 750으로는 다른 역할이 지나갈 수 없어, 목록은 보이지 않고 지나가기만 되도록 기타에 x만 더했습니다(751).

```text
learner$ AGENT_HOME=/home/agent-admin/agent-app
learner$ sudo chmod 751 /home/agent-admin
learner$ sudo install -d -o agent-admin -g agent-core -m 751 $AGENT_HOME
learner$ sudo install -d -o agent-admin -g agent-common -m 2770 $AGENT_HOME/upload_files
learner$ sudo install -d -o agent-admin -g agent-core -m 2770 $AGENT_HOME/api_keys /var/log/agent-app
learner$ sudo ls -ld /home/agent-admin $AGENT_HOME $AGENT_HOME/upload_files $AGENT_HOME/api_keys /var/log/agent-app
drwxr-x--x 3 agent-admin agent-admin  4096 Dec 25 16:55 /home/agent-admin
drwxr-x--x 4 agent-admin agent-core   4096 Dec 25 16:55 /home/agent-admin/agent-app
drwxrws--- 2 agent-admin agent-core   4096 Dec 25 16:55 /home/agent-admin/agent-app/api_keys
drwxrws--- 2 agent-admin agent-common 4096 Dec 25 16:55 /home/agent-admin/agent-app/upload_files
drwxrws--- 2 agent-admin agent-core   4096 Dec 25 16:55 /var/log/agent-app
```

`2770`의 2(setgid)는 안에 만든 파일의 그룹이 만든 사람의 개인 그룹이 아니라 디렉토리의 그룹을 따르게 합니다.

**테스터만 읽기로 제한**

```text
learner$ sudo setfacl -m u:agent-test:r-x $AGENT_HOME/upload_files
learner$ sudo setfacl -d -m u::rwx,g::rwx,o::---,u:agent-test:r-x $AGENT_HOME/upload_files
learner$ sudo getfacl -p $AGENT_HOME/upload_files
# file: /home/agent-admin/agent-app/upload_files
# owner: agent-admin
# group: agent-common
# flags: -s-
user::rwx
user:agent-test:r-x
group::rwx
mask::rwx
other::---
default:user::rwx
default:user:agent-test:r-x
default:group::rwx
default:mask::rwx
default:other::---
```

**공용 디렉토리: 역할마다 실제로 해 보기**

```text
learner$ sudo -u agent-dev sh -c "echo '업로드 시험 자료' > $AGENT_HOME/upload_files/sample.txt" && echo "dev 쓰기 됨"
dev 쓰기 됨
learner$ sudo -u agent-admin sh -c "echo '관리자가 이어 씀' >> $AGENT_HOME/upload_files/sample.txt" && echo "admin 쓰기 됨"
admin 쓰기 됨
learner$ sudo -u agent-test cat $AGENT_HOME/upload_files/sample.txt
업로드 시험 자료
관리자가 이어 씀
learner$ sudo -u agent-test touch $AGENT_HOME/upload_files/new.txt
touch: cannot touch '/home/agent-admin/agent-app/upload_files/new.txt': Permission denied
learner$ sudo -u agent-test sh -c "echo x >> $AGENT_HOME/upload_files/sample.txt"
sh: 1: cannot create /home/agent-admin/agent-app/upload_files/sample.txt: Permission denied
learner$ sudo -u agent-test rm -f $AGENT_HOME/upload_files/sample.txt
rm: cannot remove '/home/agent-admin/agent-app/upload_files/sample.txt': Permission denied
learner$ sudo getfacl -p $AGENT_HOME/upload_files/sample.txt
# file: /home/agent-admin/agent-app/upload_files/sample.txt
# owner: agent-dev
# group: agent-common
user::rw-
user:agent-test:r-x		#effective:r--
group::rwx			#effective:rw-
mask::rw-
other::---
```

`agent-dev`와 `agent-admin`은 같은 파일을 함께 고치고, `agent-test`는 읽기만 됩니다. 나중에 만든 `sample.txt`에도 `agent-test` 항목이 붙은 것은 기본 접근 제어 목록(`default:`) 덕분입니다. 이것이 없으면 디렉토리에 건 제한이 새 파일에는 이어지지 않습니다.

**보안 디렉토리: 핵심 그룹 밖은 거부**

```text
learner$ sudo -u agent-dev sh -c "ls $AGENT_HOME/api_keys && touch /var/log/agent-app/dev-test.log" && echo "dev 접근 됨"
dev 접근 됨
learner$ sudo rm /var/log/agent-app/dev-test.log
learner$ sudo -u agent-test ls $AGENT_HOME/api_keys
ls: cannot open directory '/home/agent-admin/agent-app/api_keys': Permission denied
learner$ sudo -u agent-test ls /var/log/agent-app
ls: cannot open directory '/var/log/agent-app': Permission denied
learner$ sudo -u agent-test touch /var/log/agent-app/test.log
touch: cannot touch '/var/log/agent-app/test.log': Permission denied
```

**그룹 권한만으로 안 되는 이유.** `agent-common`에는 세 계정이 모두 있습니다. 그룹 자리에 rwx를 주면 테스터도 쓸 수 있고, r-x를 주면 개발자도 못 씁니다. 파일의 권한 자리는 소유자·그룹·기타 셋뿐이고 그룹도 하나만 붙일 수 있어, "같은 그룹인데 이 사람만 다르게"를 적을 곳이 없습니다. 접근 제어 목록은 **계정 하나에 대한 줄을 더해** 줍니다. 판정 순서가 소유자 → 이름이 적힌 계정 → 그룹 → 기타라서, `agent-test`는 자기 줄(`r-x`)에서 판정이 끝나고 그룹의 rwx까지 가지 않습니다.

`mask::rwx`는 이름이 적힌 계정과 그룹이 가질 수 있는 최대 권한입니다. 나중에 `chmod g-w`를 하면 이 mask가 줄어 여러 줄이 한꺼번에 막히므로 조심해야 합니다.

## 7. 환경 변수와 키 파일 (요구사항 5)

```text
learner$ sudo tee /etc/profile.d/agent-env.sh > /dev/null << 'EOF'
> export AGENT_HOME=/home/agent-admin/agent-app
> export AGENT_PORT=15034
> export AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
> export AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
> EOF
```

새 셸을 열어 읽히는지 확인했습니다.

```text
learner$ env -i HOME=$HOME bash -l -c 'env | grep AGENT_'
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
learner$ . /etc/profile.d/agent-env.sh
```

키 값은 화면에 보이지 않게 입력받아 바로 파일로 보냈습니다.

```text
learner$ read -rsp "키 값 입력(화면에 보이지 않음): " KEY; echo
키 값 입력(화면에 보이지 않음): 
learner$ printf '%s\n' "$KEY" | sudo -u agent-admin tee "$AGENT_KEY_PATH/secret.key" > /dev/null; unset KEY
learner$ sudo chmod 640 $AGENT_KEY_PATH/secret.key
learner$ sudo ls -l $AGENT_KEY_PATH/secret.key
-rw-r----- 1 agent-admin agent-core 19 Dec 25 16:55 /home/agent-admin/agent-app/api_keys/secret.key
learner$ sudo -u agent-dev wc -lc $AGENT_KEY_PATH/secret.key
 1 19 /home/agent-admin/agent-app/api_keys/secret.key
learner$ sudo -u agent-test cat $AGENT_KEY_PATH/secret.key
cat: /home/agent-admin/agent-app/api_keys/secret.key: Permission denied
```

핵심 그룹의 `agent-dev`는 읽을 수 있고(1줄, 19바이트), `agent-test`는 거부됩니다. 값이 맞는지는 8번의 실행 점검 3단계가 확인합니다.

**절대 경로로 적은 이유:** 상대 경로는 "지금 있는 디렉토리"에 따라 다른 곳을 가리킵니다. 같은 프로그램이라도 사람이 홈에서 실행할 때, 관리자가 `/`에서 실행할 때, cron이 자동으로 실행할 때 출발점이 모두 다릅니다. `~`도 실행한 계정에 따라 바뀝니다. 절대 경로는 누가 어디서 실행하든 같은 파일입니다.

**환경 변수로 고정한 이유:** 경로와 포트를 프로그램 안에 적으면 서버마다 코드를 고쳐야 합니다. 고정하지 않으면 실행하는 사람마다 다른 디렉토리에 업로드하고, 방화벽이 연 포트와 앱의 포트가 어긋날 수 있습니다. 값이 틀리면 앱이 어떻게 멈추는지는 8번에서 확인했습니다.

**키 값을 기록에서 뺀 이유:** 이 문서는 공개 저장소에 올라갑니다. 한 번 올라간 값은 지워도 커밋 기록과 다른 사람의 복사본에 남아, 키를 새로 발급하는 것 말고는 되돌릴 방법이 없습니다. 명령에 직접 적으면 셸 기록(`~/.bash_history`)과 다른 계정이 보는 프로세스 목록에도 남습니다. 그래서 값은 보이지 않게 입력받고, 문서에는 `$AGENT_KEY_PATH`라는 경로만 적었습니다. 지금은 시험 값이지만 진짜 키를 다룰 때와 같은 방법으로 연습했습니다.

## 8. 애플리케이션 실행 점검 (요구사항 6)

```text
learner$ uname -m
x86_64
learner$ sudo install -o agent-admin -g agent-core -m 750 /opt/provided/agent-app-linux-x86 $AGENT_HOME/
```

root로 실행하면 첫 단계에서 거부됩니다.

```text
learner$ sudo env AGENT_HOME=$AGENT_HOME AGENT_PORT=$AGENT_PORT AGENT_UPLOAD_DIR=$AGENT_UPLOAD_DIR AGENT_KEY_PATH=$AGENT_KEY_PATH $AGENT_HOME/agent-app-linux-x86 2>&1 | head -8
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [FAIL]
   >>> Error: Running as 'root' is forbidden.
[2/5] Verifying Environment Variables     [FAIL]
   >>> Skipped due to previous critical failure.
[3/5] Checking Required Files             [FAIL]
   >>> Skipped due to previous critical failure.
[4/5] Checking Port Availability          [FAIL]
```

환경 변수를 하나 빠뜨렸을 때와, `AGENT_KEY_PATH`에 디렉토리 대신 파일 경로를 넣었을 때입니다.

```text
learner$ sudo -u agent-admin env AGENT_HOME=$AGENT_HOME AGENT_PORT=$AGENT_PORT AGENT_UPLOAD_DIR=$AGENT_UPLOAD_DIR $AGENT_HOME/agent-app-linux-x86 2>&1 | sed -n 2,6p
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=30034)
[2/5] Verifying Environment Variables     [FAIL]
   >>> Missing Env: AGENT_KEY_PATH
[3/5] Checking Required Files             [FAIL]
learner$ sudo -u agent-admin env AGENT_HOME=$AGENT_HOME AGENT_PORT=$AGENT_PORT AGENT_UPLOAD_DIR=$AGENT_UPLOAD_DIR AGENT_KEY_PATH=$AGENT_KEY_PATH/secret.key $AGENT_HOME/agent-app-linux-x86 2>&1 | sed -n 2,6p
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=30034)
[2/5] Verifying Environment Variables     [FAIL]
   >>> Key Path Mismatch. Expected: /home/agent-admin/agent-app/api_keys
[3/5] Checking Required Files             [FAIL]
```

네 변수를 모두 맞게 넘겨 `agent-admin`으로 실행했습니다.

```text
learner$ (sudo -u agent-admin env AGENT_HOME=$AGENT_HOME AGENT_PORT=$AGENT_PORT AGENT_UPLOAD_DIR=$AGENT_UPLOAD_DIR AGENT_KEY_PATH=$AGENT_KEY_PATH nohup $AGENT_HOME/agent-app-linux-x86 > /tmp/agent-app.log 2>&1 &); sleep 4
learner$ head -16 /tmp/agent-app.log
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=30034)
[2/5] Verifying Environment Variables     [OK]
   ... All required Envs correct
[3/5] Checking Required Files             [OK]
   ... Verified 'secret.key' with correct key string.
[4/5] Checking Port Availability          [OK]
   ... Port 15034 is available.
[5/5] Verifying Log Permission            [OK]
   ... Log directory is writable: /var/log/agent-app
------------------------------------------------------------
All Boot Checks Passed!
Agent READY
2026-12-25 16:55:58,318 [INFO] [SafetyGuard] Process priority lowered (nice=10).
2026-12-25 16:55:58,318 [INFO] Agent listening at port 15034
learner$ ss -tlnH | grep 15034
LISTEN 0      1      0.0.0.0:15034 0.0.0.0:*
learner$ ps -u agent-admin -o user:12,pid,ppid,args
USER             PID    PPID COMMAND
agent-admin      475     474 /home/agent-admin/agent-app/agent-app-linux-x86
agent-admin      476     475 /home/agent-admin/agent-app/agent-app-linux-x86
```

5단계를 모두 통과해 `Agent READY`가 나왔고 `0.0.0.0:15034`가 리슨 상태입니다. 프로세스는 둘입니다. 두 번째의 PPID가 첫 번째의 PID이므로, 본 프로세스가 작업 프로세스를 낳은 관계입니다.

바깥 PC에서 앱 포트까지 닿는지도 확인했습니다.

```text
pc$ timeout 4 bash -c "exec 3<>/dev/tcp/10.10.0.2/15034" && echo "15034 연결됨"
15034 연결됨
```

### 실행이 안 될 때 어느 단계부터 의심하나

앱은 1단계부터 차례로 확인하고, 한 단계가 실패하면 뒤 단계는 확인하지 않은 채 `[FAIL]`로 표시합니다. 그러므로 **`[FAIL]` 가운데 맨 처음 나온 것**만 진짜 원인이고, 나머지는 `Skipped`입니다.

출력을 보기 전이라면 저는 **2단계(환경 변수)를 가장 먼저 의심합니다.** 손으로는 잘 되다가 `sudo`나 cron으로 바꾸는 순간 깨지는 단계이기 때문입니다. `sudo -u agent-admin`은 원래 셸의 환경 변수를 지우고, cron은 `/etc/profile.d`를 읽지 않습니다. 위에서 변수 하나를 빠뜨리고 파일 경로를 잘못 넣은 두 실패도 모두 2단계였습니다.

| 의심 순서 | 단계 | 왜 이 순서인가 | 확인 명령 |
|---|---|---|---|
| 1 | 2 환경 변수 | 실행하는 방법이 바뀔 때마다 사라짐 | `sudo -u agent-admin env \| grep AGENT_` |
| 2 | 4 포트 | 앞서 띄운 앱이 남아 있는 경우가 흔함 | `ss -tlnp \| grep 15034` |
| 3 | 3 키 파일 | 권한이나 소유자가 바뀌면 읽지 못함 | `sudo -u agent-admin test -r $AGENT_KEY_PATH/secret.key; echo $?` |
| 4 | 5 로그 권한 | 디렉토리를 root로 만들었을 때 생김 | `sudo -u agent-admin test -w /var/log/agent-app; echo $?` |
| 5 | 1 실행 계정 | 실수로 root로 실행했을 때뿐이고 메시지가 분명함 | `whoami` |

`Agent READY`까지 나왔는데 바깥에서 접속이 안 되면 앱이 아니라 방화벽을 봅니다(`sudo ufw status`).

**일반 계정으로 실행되기 위한 조건**

| 단계 | 필요한 것 | 마련한 곳 |
|---|---|---|
| 1 실행 계정 | root가 아닐 것 | `sudo -u agent-admin` |
| 2 환경 변수 | 4종이 모두 설정됨 | 7번. `sudo`는 환경 변수를 지우므로 `env`로 다시 넘김 |
| 3 필수 파일 | 키 파일을 읽을 수 있을 것 | 7번. 소유자가 `agent-admin` |
| 4 포트 | 15034를 다른 프로그램이 쓰지 않을 것 | 1024번 이상이라 일반 계정도 열 수 있음 |
| 5 로그 | `/var/log/agent-app`에 쓸 수 있을 것 | 6번. 소유자가 `agent-admin` |
| 실행 자체 | 실행 파일의 x와 거기까지 가는 길의 x | 실행 파일 750, 홈과 기준 디렉토리 751 |

일반 계정으로 실행하는 이유는, 앱에 결함이 있어 침입당하더라도 `agent-admin`이 할 수 있는 일까지만 당하기 때문입니다. root로 돌리면 서버 전체를 내주게 됩니다.

## 9. AI의 도움을 받은 부분

명령어 구성, 실행, 이 문서의 초안을 AI(Claude)와 함께 작성했고, 출력은 모두 실제로 실행해 얻은 원문입니다.
