# 보너스: 되돌렸다가 다시 적용하기

수행 내역서 1번에 적어 둔 되돌리기 절차를 실제로 실행했습니다. 접속을 잃을 위험이 있는 SSH 포트는 되돌리지 않았습니다.

| 설정 | 되돌리는 명령어 | 다시 적용하는 명령어 |
|---|---|---|
| 방화벽 20022 | `sudo ufw delete allow 20022/tcp` | `sudo ufw allow 20022/tcp` |
| 방화벽 15034 | `sudo ufw delete allow 15034/tcp` | `sudo ufw allow 15034/tcp` |
| `agent-test` 접근 제어 목록 | `sudo setfacl -x u:agent-test -x d:u:agent-test $AGENT_HOME/upload_files` | `sudo setfacl -m u:agent-test:r-x -m d:u:agent-test:r-x $AGENT_HOME/upload_files` |

## 1. 방화벽 규칙

되돌리기

```text
learner$ sudo ufw delete allow 15034/tcp
Rule deleted
learner$ sudo ufw delete allow 20022/tcp
Rule deleted
learner$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
```

```text
pc$ timeout 4 bash -c "exec 3<>/dev/tcp/10.10.0.2/15034" && echo "15034 연결됨" || echo "15034 막힘"
15034 막힘
pc$ ssh -p 20022 learner@10.10.0.2 whoami
ssh: connect to host 10.10.0.2 port 20022: Connection timed out
```

방화벽은 켜져 있는데 허용 규칙이 없으니 바깥에서 아무것도 닿지 않습니다. 실제 서버였다면 바로 이 상태가 "접속을 잃은" 사고입니다. 저는 서버 콘솔에서 작업하고 있어서 다시 넣을 수 있었습니다.

다시 적용하기

```text
learner$ sudo ufw allow 20022/tcp
Rule added
learner$ sudo ufw allow 15034/tcp
Rule added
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

```text
pc$ timeout 4 bash -c "exec 3<>/dev/tcp/10.10.0.2/15034" && echo "15034 연결됨" || echo "15034 막힘"
15034 연결됨
pc$ ssh -p 20022 learner@10.10.0.2 whoami
learner
```

## 2. 접근 제어 목록

되돌리기

```text
learner$ . /etc/profile.d/agent-env.sh
learner$ sudo setfacl -x u:agent-test -x d:u:agent-test $AGENT_HOME/upload_files
learner$ sudo getfacl -p $AGENT_HOME/upload_files
# file: /home/agent-admin/agent-app/upload_files
# owner: agent-admin
# group: agent-common
# flags: -s-
user::rwx
group::rwx
mask::rwx
other::---
default:user::rwx
default:group::rwx
default:mask::rwx
default:other::---

learner$ sudo -u agent-test touch $AGENT_HOME/upload_files/by-test.txt && echo "test 쓰기 됨"
test 쓰기 됨
```

`agent-test`의 줄이 사라지자 그룹(`agent-common`)의 rwx로 판정되어 쓸 수 있게 되었습니다. 접근 제어 목록이 실제로 막고 있었다는 증거입니다.

다시 적용하기

```text
learner$ sudo rm $AGENT_HOME/upload_files/by-test.txt
learner$ sudo setfacl -m u:agent-test:r-x -m d:u:agent-test:r-x $AGENT_HOME/upload_files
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

learner$ sudo -u agent-test touch $AGENT_HOME/upload_files/by-test.txt
touch: cannot touch '/home/agent-admin/agent-app/upload_files/by-test.txt': Permission denied
```

## 3. 해 보고 알게 된 것

- 방화벽을 되돌릴 때는 **허용 규칙 삭제보다 `ufw disable`이 안전합니다.** 규칙만 지우면 기본 거부가 남아 내 접속까지 막힙니다.
- 원격으로만 작업해야 한다면 미리 예약을 걸어 둘 수 있습니다. 예를 들어 `(sleep 300; ufw disable) &`를 root로 실행해 두면, 접속을 잃어도 5분 뒤 방화벽이 꺼집니다. 문제가 없으면 예약을 취소합니다.
- 되돌리는 명령과 다시 적용하는 명령을 짝으로 적어 두면, 급할 때 새로 생각하지 않아도 됩니다.
