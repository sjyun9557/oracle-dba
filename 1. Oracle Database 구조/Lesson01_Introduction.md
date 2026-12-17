# Chapter 01. Oracle Database 구조

## Lesson 01. Introduction to Oracle Database

> Oracle Database 19c / Non-CDB ORCL / OS 사용자 oracle

## 0. 학습 목표

- Instance와 Database의 차이 이해
- Instance, Memory, Process, Storage의 관계 이해
- CDB, CDB$ROOT, PDB$SEED, User PDB의 역할 이해
- Multitenant의 공유 자원과 개별 자원 구분

## 1. Oracle Database Server Architecture

Oracle Database Server는 실행 영역인 Instance와 영구 저장 영역인 Database로 구성된다.

```mermaid
flowchart TD
    U[User Process] <--> S[Server Process]
    S --- P[PGA]
    S <--> M
    subgraph I[Instance]
        M[SGA]
        B[Background Processes]
    end
    M --- B
    S <--> D
    B <--> D
    subgraph D[Database]
        F[Data Files]
        C[Control Files]
        R[Online Redo Log Files]
    end
```

| 구분 | Instance | Database |
|---|---|---|
| 역할 | 데이터 처리 | 영구 저장 |
| 구성 | SGA, Background Processes | Data Files, Control Files, Online Redo Log Files |
| 종료 시 | 메모리 해제, 프로세스 종료 | 파일 유지 |
| 조회 | V$INSTANCE | V$DATABASE |

### 주요 구성요소 (보충 설명)

| 구성요소 | 역할 |
|---|---|
| User Process | 클라이언트의 SQL 요청 전달 |
| Server Process | SQL 요청 처리 및 결과 반환 |
| SGA | Oracle 프로세스가 사용하는 공유 메모리 |
| PGA | 각 Oracle 프로세스의 전용 메모리 |
| Background Processes | 기록, 복구 등 내부 관리 작업 |
| Data File | 실제 데이터 저장 |
| Control File | 데이터베이스 물리 구조 및 관리 정보 저장 |
| Online Redo Log File | 변경 재현 정보 저장 |

## 2. Oracle Multitenant Container Database: Introduction

하나의 CDB에 여러 PDB를 수용하는 구조이다. PDB는 운영 기반을 공유하지만 애플리케이션 관점에서는 독립적인 데이터베이스처럼 보인다.

| 용어 | 역할 |
|---|---|
| Container | Schema, Object 등의 논리적 경계이며 Session의 작업 범위 |
| CDB | Root와 모든 PDB를 포함하는 전체 Database |
| CDB$ROOT | 하나만 존재하는 Root Container. Oracle 공통 Metadata 및 관리 기반 |
| PDB$SEED | 새 PDB 생성용 Template. 일반적으로 READ ONLY |
| User PDB | 업무 Schema, Table, 사용자 데이터 저장 |

하나의 CDB에는 CDB$ROOT, PDB$SEED, 0개 이상의 User PDB가 포함될 수 있다.

## 3. Oracle Multitenant Container Database: Architecture

```mermaid
flowchart TD
    I[Instance: SGA + Background Processes] --- C
    subgraph C[CDB]
        ROOT[CDB$ROOT: 개별 Datafiles]
        SEED[PDB$SEED: 개별 Datafiles]
        SALES[SALES PDB: 개별 Datafiles]
        HR[HR PDB: 개별 Datafiles]
        CF[공유 Control Files]
        RL[공유 Online Redo Logs]
    end
```

| 범위 | 구성요소 |
|---|---|
| 공유 | SGA, Background Processes, Control Files, Online Redo Log Files, Oracle 공통 Metadata |
| Container별 소유 | Container별 Data Dictionary 정보, Tablespaces, Data Files, Schema, 업무 데이터 |
| 설정에 따라 다름 | Undo Tablespace |

- Shared Undo Mode: Single Instance 기준 Undo Tablespace 공유.
- Local Undo Mode: 각 Container가 자신의 Undo Tablespace 사용.
- CDB$ROOT의 Datafile이 모든 PDB의 업무 데이터를 저장하는 것은 아니다.
- Current Container: 현재 Session의 작업 범위. 일반적으로 해당 Container의 데이터와 Metadata를 조회한다. 적절한 권한을 가진 Common User는 Container 전환이 가능하다.

> 현재 실습 환경은 Non-CDB이므로 PDB 생성, Container 전환, PDB 상태 변경은 실습하지 않는다.

## 4. 확인 실습: Non-CDB의 Instance와 Database

전제: ORCL이 생성되어 OPEN 상태이며 oracle OS 계정으로 접속한다. 로컬 OS 인증에는 Listener가 필요하지 않다.

### 4.1 Linux Terminal

```bash
echo "$ORACLE_SID"
sqlplus / as sysdba
```

- ORACLE_SID: 로컬 대상 Instance 식별 환경변수. 예시 결과 ORCL.
- sqlplus / as sysdba: OS 인증을 이용한 SYSDBA 접속. 적절한 OS 권한 필요.

### 4.2 SQL*Plus

```sql
SHOW USER

SELECT name, cdb, open_mode FROM v$database;

SELECT instance_name, status FROM v$instance;

SELECT sys_context('USERENV','DB_NAME') AS db_name FROM dual;

EXIT
```

| 명령 | 예시 결과 | 의미 |
|---|---|---|
| SHOW USER | SYS | 현재 DB 사용자 |
| V$DATABASE 조회 | ORCL / NO / READ WRITE | DB 이름, Non-CDB 여부, 개방 상태 |
| V$INSTANCE 조회 | ORCL / OPEN | Instance 이름 및 상태 |
| SYS_CONTEXT 조회 | orcl | 현재 Session의 DB 이름 |
| EXIT | 접속 종료 | Instance 종료가 아님 |

CDB=NO이면 Non-CDB, YES이면 CDB이다. 출력은 교재 예시이며 실제 환경에 따라 다를 수 있다.

### 4.3 보충 설명: 기동 상태 및 오류

| V$INSTANCE.STATUS | 기동 단계 | 의미 |
|---|---|---|
| STARTED | NOMOUNT | SGA 및 Background Processes 기동 |
| MOUNTED | MOUNT | Control File 개방 |
| OPEN | OPEN | Data File 및 Online Redo Log File 개방 |

| 오류 | 확인 사항 |
|---|---|
| ORA-01034 / ORA-27101 | Instance 기동 여부, ORACLE_SID 확인 |
| ORA-01507 | Database MOUNT 여부 확인 |
| ORA-01031 | 권한 확인 |
| sqlplus: command not found | ORACLE_HOME, PATH 확인 |

## 5. 핵심 정리 및 이해 점검

1. Instance의 두 구성요소는? **SGA와 Background Processes.**
2. 서버 종료 후 남는 것은? **Database 파일.**
3. 새 PDB 생성용 Template은? **PDB$SEED.**
4. PDB마다 Control File과 Online Redo Log File이 있는가? **아니다. CDB 단위로 공유한다.**
5. PDB마다 Datafile을 가지는가? **그렇다. 각 Container는 자신의 Tablespace 및 Datafile을 가진다.**

### 추가 복습

- SGA와 PGA의 차이: 공유 메모리와 프로세스 전용 메모리.
- Undo는 항상 공유되는가? 아니다. Local/Shared Undo 설정에 따라 다르다.
- Non-CDB 확인: `SELECT cdb FROM v$database;` 결과 NO.
- EXIT는 Instance를 종료하는가? 아니다.

---
