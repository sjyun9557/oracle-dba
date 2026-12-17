# Lesson 02. Accessing an Oracle Database

## Oracle Database 접속과 관리도구 실습


Single Database ORCL · Dedicated Server 환경에서 SQL*Plus를 실행하고, Server 내부의 Local 인증과 Session을 직접 확인합니다.

## 01. GOALS & TOOLS — 실습 목표 및 도구

SQL*Plus 프로그램 실행과 Database 접속은 서로 다른 단계입니다. 먼저 Oracle 환경과 실행 파일을 확인하고, 현재 Server의 `ORACLE_SID=ORCL`이 가리키는 Instance에 Local 방식으로 접속합니다.

| 단계 | 내용 |
|---|---|
| 1. 환경 | oracle OS User, ORACLE_HOME, ORACLE_SID, PATH 확인 |
| 2. 관리자 접속 | Local OS Authentication으로 SYSDBA 접속 |
| 3. 일반 관리 계정 | Local Password Authentication으로 SYSTEM 접속 |
| 4. 관찰 | V$SESSION, SQL Script와 오류 경계 확인 |

| 도구 | 주요 목적 | 이번 실습 |
|---|---|---|
| MobaXterm | Windows에서 Oracle Linux Server의 Shell에 SSH 접속 | 필수 |
| SQL*Plus | SQL, SQL*Plus Command와 Database 관리 명령 실행 | 필수 |
| vi | 반복 실행할 SQL Script 파일 작성 | 06에서 사용 |
| DBCA | Database 생성과 구성 | 앞 단계에서 완료 |
| SQL Developer | GUI 방식의 SQL 작성과 Object 탐색 | Listener 구성 전이므로 사용하지 않음 |

## 02. READY — Local 접속 전 환경 확인

**Terminal A · Oracle Linux · OS User: oracle**

```bash
whoami
echo $ORACLE_HOME
echo $ORACLE_SID
command -v sqlplus
sqlplus -v
ps -ef | grep '[p]mon'
```

실행 결과 예시:

```text
oracle
/u01/app/oracle/product/19.0.0/dbhome_1
ORCL
/u01/app/oracle/product/19.0.0/dbhome_1/bin/sqlplus
SQL*Plus: Release 19.0.0.0.0 - Production
oracle ... ora_pmon_ORCL
```

- `command -v`와 `sqlplus -v`는 Shell이 실행 파일을 찾고 SQL*Plus Process를 시작할 수 있음을 확인합니다. 아직 Database Session을 만든 것은 아닙니다.
- `ORACLE_SID=ORCL`과 `ora_pmon_ORCL`을 대조합니다. SID가 다르면 다른 Instance를 찾거나 접속 오류가 발생할 수 있습니다.

## 03. LOCAL SYSDBA — OSDBA Group을 이용한 접속

Database Server의 OSDBA Group에 속한 `oracle` User가 Password 없이 Local 관리자 인증을 사용합니다. Linux의 `oracle`과 Database의 `SYS`는 같은 계정이 아닙니다.

**Terminal A · OS User: oracle · Database User: SYS AS SYSDBA**

```bash
sqlplus / as sysdba
```

```sql
SHOW USER
SELECT instance_name, status FROM v$instance;
SELECT name, cdb, open_mode FROM v$database;
SELECT server
FROM v$session
WHERE sid = (SELECT DISTINCT sid FROM v$mystat);
```

```text
USER is "SYS"

INSTANCE_NAME  STATUS
-------------  ------
ORCL           OPEN

NAME  CDB  OPEN_MODE
----  ---  ----------
ORCL  NO   READ WRITE

SERVER
---------
DEDICATED
```

```sql
EXIT
```

## 04. LOCAL SYSTEM — 접속 식별자 없이 Password 인증

`sqlplus system`은 현재 ORACLE_SID가 선택한 Local Instance에 접속합니다(별도의 기본 접속 식별자 설정이 없는 실습 환경 기준). Password는 DBCA에서 지정한 SYSTEM Password를 Prompt에 입력하며 화면에는 표시되지 않습니다.

**Terminal A · OS User: oracle · Database User: SYSTEM · Local Password Authentication**

```bash
sqlplus system
```

```sql
SHOW USER
SELECT SYS_CONTEXT('USERENV','DB_NAME') AS db_name,
       SYS_CONTEXT('USERENV','INSTANCE_NAME') AS instance_name
FROM dual;
```

```text
USER is "SYSTEM"

DB_NAME  INSTANCE_NAME
-------  -------------
ORCL     ORCL
```

```sql
EXIT
```

## 05. SESSION — 같은 User로 접속해도 Session은 각각 생성됩니다

Connection은 Client Process와 Instance 사이의 통신 경로이고, Session은 Database가 유지하는 Login 상태입니다. 같은 SYSTEM User로 두 번 접속하면 서로 다른 SID와 SERIAL#를 가진 두 Session이 만들어집니다.

### Terminal A · 첫 번째 SYSTEM Session

```bash
sqlplus system
```

```sql
SELECT sid, serial#
FROM v$session
WHERE audsid = SYS_CONTEXT('USERENV','SESSIONID');
```

```text
SID  SERIAL#
---  -------
143  31821
```

### Terminal B · 두 번째 SYSTEM Session

```bash
sqlplus system
```

```sql
SELECT sid, serial#
FROM v$session
WHERE audsid = SYS_CONTEXT('USERENV','SESSIONID');
```

```text
SID  SERIAL#
---  -------
261  19407
```

### Terminal C · SYSDBA에서 두 SYSTEM Session 관찰

A와 B의 접속을 유지한 상태에서 실행합니다.

```bash
sqlplus / as sysdba
```

```sql
SELECT sid, serial#, username, status, program
FROM v$session
WHERE username = 'SYSTEM'
ORDER BY sid;
```

```text
SID  SERIAL#  USERNAME  STATUS  PROGRAM
---  -------  --------  ------  ---------------
143  31821    SYSTEM    ACTIVE  sqlplus@db19c
261  19407    SYSTEM    ACTIVE  sqlplus@db19c
```

> 위 결과는 원본의 예시입니다. 실제 SID, SERIAL# 및 STATUS는 달라질 수 있으며, SQL 입력을 기다리는 Session은 일반적으로 INACTIVE입니다.

관찰을 마치면 각 Terminal의 SQL*Plus에서 `EXIT`를 실행합니다.

## 06. SQL SCRIPT — 반복 조회를 전용 Directory에 저장

### Terminal A · Linux Shell · OS User: oracle

```bash
mkdir -p /home/oracle/sql
ls -ld /home/oracle/sql
vi /home/oracle/sql/check_local_connection.sql
```

`ls -ld` 결과 예시:

```text
drwxr-xr-x ... oracle oinstall ... /home/oracle/sql
```

`mkdir -p`는 Directory가 없으면 만들고 이미 있으면 오류 없이 그대로 사용합니다. vi 명령에는 저장할 Script의 전체 경로를 표시합니다.

`i`로 입력 모드에 들어가 아래 내용을 작성합니다. Prompt는 파일에 입력하지 않습니다. Esc를 누르고 `:wq`, Enter로 저장합니다.

### check_local_connection.sql

```sql
SET LINESIZE 140
COLUMN db_name FORMAT A10
COLUMN instance_name FORMAT A15

SELECT SYS_CONTEXT('USERENV','DB_NAME') AS db_name,
       SYS_CONTEXT('USERENV','INSTANCE_NAME') AS instance_name
FROM dual;
```

### Terminal A · Database User: SYSTEM · Script 실행

```bash
sqlplus system
```

```sql
@/home/oracle/sql/check_local_connection.sql
```

```text
DB_NAME  INSTANCE_NAME
-------  -------------
ORCL     ORCL
```

```sql
EXIT
```

**앞으로의 Script 경로 규칙**

- Linux에서 작성: `vi /home/oracle/sql/파일명.sql`
- SQL*Plus에서 실행: `@/home/oracle/sql/파일명.sql`

## 07. TROUBLESHOOTING — 오류 발생 단계 구분

| 오류·증상 | 실패 단계 | 먼저 확인할 내용 |
|---|---|---|
| `sqlplus: command not found` | Linux 실행 파일 탐색 | Login Profile, ORACLE_HOME, PATH, `command -v sqlplus` |
| ORA-12162 | Local 대상 선택 | ORACLE_SID가 비어 있거나 잘못되었는지 확인 |
| ORA-01034 / ORA-27101 | Instance 접속 | ORACLE_SID와 PMON 이름, Instance 기동 상태 확인 |
| ORA-01017 | Password 인증 | Database User와 DBCA에서 지정한 Password 확인 |
| ORA-01031 | SYSDBA 권한 | 현재 OS User의 OSDBA Group과 접속 문법 확인 |

### Terminal A · Local 실행 흐름 확인

```bash
whoami
echo $ORACLE_HOME
echo $ORACLE_SID
command -v sqlplus
ps -ef | grep '[p]mon'
```

```text
oracle
/u01/app/oracle/product/19.0.0/dbhome_1
ORCL
/u01/app/oracle/product/19.0.0/dbhome_1/bin/sqlplus
oracle ... ora_pmon_ORCL
```

> 진단 원칙: 오류를 해결하기 전에 권한이나 파일을 변경하지 않습니다. OS User → 환경 변수 → 실행 파일 → Instance → 인증 순서로 실패 범위를 좁힙니다.

## 08. CHECK — Local 접속 실습 관찰 결과

- [ ] 현재 OS User가 oracle인지 확인했습니다.
- [ ] ORACLE_SID=ORCL과 ora_pmon_ORCL을 대조했습니다.
- [ ] CDB=NO로 Non-CDB 환경을 확인했습니다.
- [ ] SYSDBA의 Local OS 인증과 SYSTEM의 Local Password 인증을 구분합니다.
- [ ] V$SESSION.SERVER=DEDICATED로 Dedicated Server Session을 확인했습니다.
- [ ] 같은 User로 접속해도 SID·SERIAL#가 다른 Session이 만들어짐을 확인했습니다.
- [ ] SQL Script를 저장하고 @파일명으로 실행했습니다.
- [ ] 모든 SQL*Plus Session에서 EXIT를 실행했습니다.

### 한 문장 결론

Listener가 구성되지 않은 현재 단계에서도 Database Server 내부에서는 ORACLE_SID를 기준으로 SQL*Plus가 Non-CDB ORCL에 Local 접속할 수 있으며, 현재 Session은 Dedicated Server Process를 사용합니다.
