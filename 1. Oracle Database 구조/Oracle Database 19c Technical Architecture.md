# Oracle Database 19c Technical Architecture

## 01. 전체 처리 흐름

```mermaid
flowchart LR
 A[Client / User Process] --> B[Listener]
 B --> C[Server Process]
 C <--> D[Instance Memory]
 D <--> E[Background Processes]
 E <--> F[Database Files]
```

| 구성 | 역할 |
|---|---|
| Client | SQL 요청 및 결과 수신 |
| Listener | 네트워크 연결 요청 수신 및 연결 설정 |
| Server Process | SQL 파싱, 실행, 결과 반환 |
| Memory | SQL, 데이터 블록, 변경 정보 등을 임시 저장 |
| Background Processes | 디스크 기록, 복구, 유지 관리 |
| Database Files | 데이터와 복구 정보의 영구 저장 |

## 02. Database Server와 Instance

- Database Server = Instance + Database
- Instance = SGA + Background Processes
- Database = Datafiles + Control Files + Online Redo Log Files
- Server Process는 사용자 SQL을 처리하며 자신의 PGA를 사용한다.
- Instance가 종료되어도 Database 파일은 디스크에 남는다.

```mermaid
flowchart TD
 U[User Process] <--> S[Server Process]
 S --- P[PGA]
 S <--> M[SGA]
 subgraph I[Instance]
 M --- B[Background Processes]
 end
 B <--> D[Database Files]
 S <--> D
```

### Database Instance

Instance는 Database에 접근하기 위한 실행 환경이다. 시작 시 Parameter File을 읽고 메모리를 할당하며 Background Process를 시작한다.

| 단계 | 처리 |
|---|---|
| NOMOUNT | Parameter File 읽기, SGA 할당, Background Processes 시작 |
| MOUNT | Control File을 열어 Database 구조 확인 |
| OPEN | Datafile 및 Online Redo Log File을 열어 정상 사용 가능 |

## 03. Memory Architecture

### Oracle Memory 구조

| 구분 | 설명 |
|---|---|
| SGA (System Global Area) | Instance 내 여러 프로세스가 공유하는 메모리 |
| PGA (Program Global Area) | 개별 Oracle Process 전용 메모리 |
| UGA (User Global Area) | 사용자 Session 상태 정보 저장 |

```mermaid
flowchart TD
 M[Oracle Memory] --> S[SGA]
 M --> P[PGA]
 S --> SP[Shared Pool]
 S --> BC[Database Buffer Cache]
 S --> RL[Redo Log Buffer]
 S --> LP[Large Pool]
 S --> JP[Java Pool]
 S --> ST[Streams Pool]
 S --> F[Fixed SGA]
 P --> W[SQL Work Areas]
 P --> PS[Process State]
```

### SGA 구성요소

| 구성요소 | 역할 |
|---|---|
| Shared Pool | SQL, PL/SQL, Data Dictionary 정보 공유 |
| Database Buffer Cache | Datafile에서 읽은 데이터 블록 캐싱 |
| Redo Log Buffer | 변경 재현에 필요한 Redo Entry 저장 |
| Large Pool | RMAN, Parallel Execution, Shared Server 등의 대규모 메모리 할당 |
| Java Pool | JVM 관련 데이터와 코드 저장 |
| Streams Pool | Streams 및 관련 기능의 메모리 |
| Fixed SGA | Instance 상태 및 내부 관리 정보 |

### Background Process와 메모리

Background Process 역시 개별 PGA를 가지며 SGA를 공유한다. Server Process와 Background Process는 역할에 따라 공유 메모리의 정보를 읽거나 변경한다.

### PGA·UGA와 SQL 실행 영역

- PGA는 프로세스 전용 메모리이며 SQL 실행 시 정렬, 해시 조인 등의 작업에 사용된다.
- UGA는 Session 상태, 로그인 정보, Cursor 상태 등을 관리한다.
- Dedicated Server에서는 UGA가 PGA에 위치한다.
- Shared Server에서는 UGA가 SGA에 위치한다. Large Pool이 구성되어 있으면 이를 사용할 수 있다.

| SQL Work Area | 역할 |
|---|---|
| Sort Area | ORDER BY, GROUP BY 등의 정렬 |
| Hash Area | Hash Join 등의 해시 처리 |
| Bitmap Merge Area | Bitmap Index 병합 |
| Bitmap Create Area | Bitmap Index 생성 |

| 메모리 관리 | 설명 |
|---|---|
| AMM | MEMORY_TARGET을 이용해 SGA와 PGA 목표 크기를 자동 관리 |
| ASMM | SGA_TARGET을 이용해 SGA 구성요소 자동 관리, PGA는 별도 관리 |
| PGA_AGGREGATE_TARGET | 자동 PGA 메모리 관리의 목표값 |
| WORKAREA_SIZE_POLICY | SQL Work Area의 AUTO/MANUAL 관리 방식 |

### Shared Pool

| 구성 | 역할 |
|---|---|
| Library Cache | SQL 및 PL/SQL의 파싱 결과, 실행 계획 등 공유 |
| Data Dictionary Cache | 사용자, 권한, 테이블, 컬럼 등 객체 Metadata 캐싱 |
| Server Result Cache | SQL Query 및 PL/SQL Function 결과 캐싱 |
| Reserved Pool | 큰 연속 메모리 할당 요청 처리 |

동일하거나 공유 가능한 SQL의 기존 Cursor를 재사용하면 Soft Parse가 가능하다. 재사용할 수 없는 SQL은 Hard Parse를 수행하며 실행 계획 생성 등의 비용이 발생한다.

### Large Pool

Large Pool은 선택적 SGA 구성요소로 Shared Pool의 부담을 줄인다.

| 사용처 | 역할 |
|---|---|
| Shared Server | Session의 UGA 저장 |
| RMAN | 백업 및 복구 I/O Buffer |
| Parallel Execution | 병렬 프로세스 간 메시지 Buffer |

### Database Buffer Cache

Datafile의 데이터 블록을 메모리에 저장하여 반복적인 디스크 읽기를 줄인다. SQL이 필요한 블록을 찾으면 Cache에서 읽고, 없으면 Datafile에서 읽어온다.

| Buffer 상태 | 의미 |
|---|---|
| Unused | 아직 사용되지 않은 Buffer |
| Clean | 변경되지 않았거나 변경 내용이 디스크에 기록된 Buffer |
| Dirty | 변경되었으나 Datafile에 아직 기록되지 않은 Buffer |
| Pinned | 프로세스가 사용 중인 Buffer |

| Buffer Pool | 역할 |
|---|---|
| DEFAULT | 일반적인 블록 캐싱 |
| KEEP | 반복 사용되는 블록을 오래 유지하도록 구성 |
| RECYCLE | 재사용 가능성이 낮은 블록을 위한 별도 Pool |

DBWn이 Dirty Buffer를 Datafile에 기록한다. COMMIT이 반드시 Datafile 기록을 의미하는 것은 아니다.

### Redo Log Buffer

Redo Log Buffer는 Database 변경을 재현하기 위한 Redo Entry를 저장하는 순환형 메모리 영역이다.

```mermaid
flowchart LR
 S[Server Process] --> B[Database Buffer Cache]
 S --> R[Redo Log Buffer]
 B --> W[DBWn]
 W --> D[Datafile]
 R --> L[LGWR]
 L --> O[Online Redo Log]
```

- LGWR가 Redo Log Buffer의 정보를 Online Redo Log File에 기록한다.
- COMMIT 시 일반적인 동기 커밋에서는 관련 Redo가 디스크에 기록된 뒤 성공을 반환한다.
- Write-Ahead Logging 원칙에 따라 변경 블록을 기록하기 전에 관련 Redo가 먼저 디스크에 기록되어야 한다.

## 04. 주요 Background Processes

| Process | 명칭 | 역할 |
|---|---|---|
| PMON | Process Monitor | 비정상 종료 프로세스 감지 및 정리 조정 |
| CLMN / CLnn | Cleanup Processes | 종료된 프로세스의 자원 정리 |
| PMAN | Process Manager | 여러 종류의 Oracle Process 시작 및 종료 관리 |
| LREG | Listener Registration | Instance와 Service 정보를 Listener에 등록 |
| SMON | System Monitor | Instance Recovery 및 시스템 유지 관리 |
| DBWn | Database Writer | Dirty Buffer를 Datafile에 기록 |
| CKPT | Checkpoint | Checkpoint 정보 갱신 및 DBWn에 기록 요청 |
| LGWR | Log Writer | Redo를 Online Redo Log에 기록 |
| ARCn | Archiver | 사용이 끝난 Online Redo Log를 Archive Log로 복사 |
| MMON / MMNL | Manageability Monitor | AWR 등 성능 통계 관리 |
| RECO | Recoverer | 분산 트랜잭션 장애 복구 |
| RVWR | Recovery Writer | Flashback Log 기록 |
| CTWR | Change Tracking Writer | Block Change Tracking File 기록 |

### PMON — Process Monitor Process

비정상 종료된 프로세스를 감지하고 Cleanup Process를 통해 자원 정리를 조정한다. Oracle 19c에서는 CLMN 및 CLnn이 정리 작업을 수행할 수 있다.

### PMAN — Process Manager Process

Dispatcher, Shared Server, Connection Broker, Job Queue 및 Restartable Background Process 등 여러 프로세스의 생명주기를 관리한다.

### LREG — Listener Registration Process

Instance, Service, Handler 등의 정보를 Listener에 동적으로 등록한다. `ALTER SYSTEM REGISTER;`로 즉시 등록을 요청할 수 있다.

### SMON — System Monitor Process

Instance 비정상 종료 후 재기동 시 필요한 Instance Recovery를 수행하고 시스템 유지 관리 작업을 처리한다.

### DBWn — Database Writer Process

Database Buffer Cache의 Dirty Buffer를 Datafile에 기록한다. Free Buffer 부족, Checkpoint 등의 상황에서 기록이 이루어진다.

### CKPT — Checkpoint Process

Control File 및 Datafile Header에 Checkpoint 정보를 갱신하고 DBWn에 기록을 요청한다. CKPT가 직접 데이터 블록을 기록하는 것은 아니다.

### LGWR — Log Writer Process

Redo Log Buffer의 Redo Entry를 Online Redo Log File에 기록한다. COMMIT, 일정 시간 경과, Buffer 사용량 등의 조건에 의해 기록한다.

### ARCn — Archiver Process

ARCHIVELOG Mode에서 사용이 끝난 Online Redo Log를 Archived Redo Log로 복사한다. Media Recovery에 필요한 과거 변경 이력을 보존한다.

## 05. Physical Database Structures

| 파일 | 역할 |
|---|---|
| Data Files | 실제 데이터 및 객체 정보 저장 |
| Online Redo Log Files | Database 변경 재현 정보 저장 |
| Control Files | Database 물리 구조 및 상태 Metadata 저장 |

### Data Files

- Tablespace는 논리적 저장 단위이며 하나 이상의 Datafile로 구성된다.
- Datafile은 하나의 Tablespace에 속한다.
- Segment, Extent, Oracle Data Block의 논리 구조는 Datafile의 물리 저장 공간에 대응한다.

```text
Tablespace
 └─ Segment
     └─ Extent
         └─ Oracle Data Block
```

### Online Redo Log Files

- Database 변경을 재현하기 위한 Redo 정보를 기록한다.
- 최소 두 개의 Redo Log Group이 필요하다.
- 각 Group은 하나 이상의 Member를 가질 수 있다.
- 같은 Group의 Member에는 동일한 Redo가 기록된다(Multiplexing).
- LGWR는 Group을 순환하며 기록하고 Log Switch 시 다음 Group으로 이동한다.

| 상태 | 의미 |
|---|---|
| CURRENT | 현재 LGWR가 기록하는 Group |
| ACTIVE | Instance Recovery에 아직 필요한 Group |
| INACTIVE | Instance Recovery에 더 이상 필요하지 않은 Group |
| UNUSED | 아직 사용되지 않은 Group |

### Control Files

| 저장되는 대표 정보 | 내용 |
|---|---|
| Database Identity | Database Name, DBID, Database 생성 시간 |
| Physical File 정보 | Data File과 Online Redo Log File의 이름·위치·상태, Archived Redo Log History, Tablespace 관련 정보 |
| Recovery 정보 | Current Log Sequence Number, Checkpoint Information, RMAN Backup 및 Recovery Repository 정보 |

```text
Control File
├─ Database Name · DBID · Creation Timestamp
├─ Data File · Online Redo Log File 정보
├─ Checkpoint · Log Sequence 정보
└─ Backup · Recovery Metadata
```

- Control File 손실은 Database 운영에 직접 영향을 주므로 동일한 Copy를 서로 다른 Disk에 Multiplexing하는 구성을 권장한다.
- Control File은 일반 Text Editor로 수정하는 파일이 아니다.

## 06. System Files와 운영·복구 자료

### Database System Files 

| 파일 | 역할 |
|---|---|
| Control Files | Database의 물리 구조와 상태에 관한 Metadata 기록. Multiplexing 가능 |
| Parameter File | Instance 시작에 사용하는 Initialization Parameter 저장 |
| Online Redo Logs | Database 변경 기록. Group과 Member 구조 및 Multiplexing |
| Archived Redo Logs | ARCHIVELOG Mode에서 사용이 끝난 Online Redo Log 복사본 보관 |
| ADR | 진단 자료 저장 |
| Backup File | 백업 및 복구 자료 |
| Password File | 관리자 권한 인증 지원 |
| Wallet | 암호화 키 및 인증 관련 정보 저장 |
| Block Change Tracking File | 증분 백업을 위한 변경 블록 추적 |
| Flashback Log | Flashback Database에 필요한 과거 블록 정보 저장 |

정상적인 Database OPEN에는 Datafile도 필요하다. Control File, Online Redo Log, Archived Redo Log는 장애 대응을 위해 여러 사본이나 Member로 구성할 수 있다.

### Automatic Diagnostic Repository (ADR) 

ADR은 Oracle Database가 생성하는 진단 자료를 저장하는 File-based Repository이다.

| 진단 자료 | 내용 |
|---|---|
| Background Trace Files | Background Process 진단 정보 |
| Foreground Trace Files | Foreground Process 진단 정보 |
| Dump Files | 오류 분석용 Dump |
| Health Monitor Reports | 상태 점검 결과 |
| Incident Packages | 장애 관련 자료 묶음 |
| Incident Dumps | 특정 장애의 상세 진단 자료 |
| Alert Log File | 주요 Database 이벤트 및 오류 기록 |

- Background Trace 예: `mytest_reco_10355.trc`
- Foreground Trace 예: `mytest_ora_10304.trc`

### Backup Files 

```mermaid
flowchart TD
 B[Backup] --> L[Logical Backup]
 B --> P[Physical Backup]
 L --> E[Data Pump Export]
 E --> D[Dump Files]
 P --> R[RMAN]
 P --> O[Operating System Utilities]
 R --> I[Image Copies]
 R --> S[Backup Sets]
 S --> BP[Backup Pieces]
 O --> I
 R --> M[MML / SBT Software]
 M --> T[Tape]
 M --> A[Recovery Appliance]
 M --> C[Cloud Backup Service]
```

| 구분 | 설명 |
|---|---|
| Logical Backup | Data Pump를 이용하여 데이터와 객체 Metadata를 Dump File로 추출 |
| Physical Backup | RMAN 또는 운영체제 도구를 이용한 물리 파일 백업 |
| Image Copy | Datafile, Control File, Archived Redo Log 등을 원래 형식과 같은 형태로 복사한 Physical Backup |
| Backup Set | RMAN이 만드는 하나 이상의 Backup Piece로 구성되는 백업 |
| MML / SBT | Media Management Library와 System Backup to Tape Interface를 통해 Tape, Cloud Storage, Recovery Appliance 등에 백업 전송 |

## 07. 핵심 구조 한눈에 보기

| 구분 | 핵심 관계 |
|---|---|
| Instance | SGA + Background Processes |
| Database | Datafiles + Control Files + Online Redo Logs |
| Client 처리 | Listener가 연결을 받고 Server Process가 SQL을 처리 |
| Data 변경 | Buffer Cache의 변경 Block은 DBWn이 Datafile에 기록하고, Redo Log Buffer의 Redo는 LGWR가 Online Redo Log에 기록 |
| CDB/PDB | Control File과 Online Redo Logs는 CDB 수준에서 공유하며 각 Container는 자신에게 속한 Datafile을 가짐 |

전체 흐름은 **Client 요청 → Instance의 Memory와 Process → Database File**의 관계를 중심으로 이해한다.
