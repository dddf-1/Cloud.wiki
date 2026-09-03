# 1단계 - EC2 + Docker Compose 기반 초기 배포 설계

## 1. 이 구조가 우리 서비스에 필요한 이유

Release 1은 익명화된 POS 엑셀·CSV를 업로드한 뒤 원본을 보존하고, 정제한 주문·메뉴 데이터를 기반으로 월간 변화와 AI 운영 개선안을 보여주는 데모입니다. 팀은 풀스택 2명, AI 2명, 클라우드 2명으로 구성되어 있고, 첫 데모까지 기능·데이터 계약·배포를 함께 완성해야 합니다.

현재 우선순위는 대규모 자동 확장이 아니라 다음 사용자 흐름을 짧은 기간 안에 반복 배포하고 재현하는 것입니다.

> POS 파일 업로드 → 원본 보존 → 검증·정제 → RDS 적재 → 월간 분석 → AI 개선안 조회

Backend와 AI를 같은 서버에 두면 AI 파일 처리의 CPU·메모리 사용이 업로드 API와 대시보드 응답에 영향을 줄 수 있습니다. 따라서 두 애플리케이션은 별도 EC2로 분리하되, 각 서버 안에서는 Docker Compose를 단일 배포 단위로 사용합니다. Kubernetes는 서버 수와 트래픽보다 클러스터 운영 부담이 더 큰 현재 단계에서는 제외합니다.

## 2. 초기 서비스 규모와 운영 가정

아직 실제 운영 지표가 없으므로 아래 수치는 Release 1 설계를 위한 가정입니다. 데모와 샘플 부하 테스트 결과를 문서에 누적하고 측정값으로 교체합니다.

| 항목 | Release 1 가정 | 설계에 미치는 영향 |
| --- | --- | --- |
| 등록 매장 | 협조 매장 1곳, 파일 형식 1종으로 시작해 최대 10곳 검증 | 다중 테넌트 경계는 두되 수평 확장은 만들지 않습니다. |
| 동시 사용자 | 최대 20명 | Backend EC2 1대로 시작합니다. |
| Peak Traffic | API 10 RPS 이하 | Auto Scaling보다 정확한 로그와 부하 기준선을 우선합니다. |
| 업로드 | 매장당 월 1~4회, 파일당 최대 100 MB·10만 행 | 브라우저가 S3로 직접 업로드하고 애플리케이션 서버를 우회합니다. |
| 배포 빈도 | 주 2~5회 | 사람이 서버에 접속하지 않는 반복 배포 경로가 필요합니다. |
| 계획된 중단 | Backend 5분 이내 허용, AI 작업은 재시도 가능 | 초기에는 Recreate 배포를 허용합니다. |
| 장애 복구 | RTO 4시간, RPO 24시간 이내 | Single-AZ와 일일 백업을 MVP 절충으로 수용합니다. |
| 비용 | 월 USD 200 안팎을 목표로 Budget 알림 설정 | 고가용성·캐시·큐·GPU는 측정 근거가 생길 때 추가합니다. |

비용은 리전, 전송량, 로그량에 따라 달라지는 설계용 범위입니다. 실제 생성 전 AWS Pricing Calculator로 다시 계산하고 팀의 교육·지원 크레딧과 월 상한을 반영합니다.

## 3. 검토한 배포 구조

| 후보 | 장점 | 현재 서비스에서 감수해야 할 문제 | 결정 |
| --- | --- | --- | --- |
| EC2 1대에 Backend·AI 배치 | 가장 저렴하고 배포가 단순합니다. | AI 작업이 API 응답을 방해하고 한 서버 장애가 전체 기능 장애가 됩니다. | 제외 |
| Backend·AI EC2 각 1대 | 자원·장애·배포 범위를 서비스별로 격리합니다. | 서버 패치·로그·비용 대상이 2배가 됩니다. | **선택** |
| ECS Fargate | 서버 운영 부담과 태스크 배포가 줄어듭니다. | 현재 팀이 학습하려는 EC2·Docker 운영 흐름이 가려지고 서비스 개념이 추가됩니다. | 운영 부담이 커질 때 검토 |
| EKS | 컨테이너 배치·복구·확장 자동화가 강합니다. | 2개 애플리케이션을 위해 클러스터·노드·애드온을 운영하는 비용이 과합니다. | 초기 제외 |

## 4. 초기 MVP 아키텍처

```mermaid
flowchart TB
    USER["카페 점주 브라우저"]
    DNS["Route 53 · ACM"]
    CF["CloudFront"]
    FE["Private S3\nFrontend 정적 빌드"]
    ALB["Application Load Balancer"]
    BE["Private EC2 t3.medium 후보\nBackend Docker Compose"]
    AI["Private EC2 t3.medium 후보\nAI Worker Docker Compose"]
    RDS["RDS PostgreSQL Single-AZ\n업로드·작업·정제 데이터"]
    S3["Private S3\nraw · processed · quarantine"]
    ECR["Amazon ECR\nBackend · AI Image"]
    SM["Secrets Manager · KMS"]
    SSM["Systems Manager"]
    OBS["CloudWatch · CloudTrail · Budget"]

    USER --> DNS
    DNS --> CF --> FE
    DNS --> ALB --> BE
    BE -->|"Presigned POST 발급"| USER
    USER -->|"원본 직접 업로드"| S3
    BE -->|"업로드·작업 생성"| RDS
    AI -->|"작업 임대·결과 저장"| RDS
    AI -->|"raw 읽기·결과/오류 쓰기"| S3
    ECR --> BE
    ECR --> AI
    BE --> SM
    AI --> SM
    SSM --> BE
    SSM --> AI
    BE --> OBS
    AI --> OBS
```

Frontend는 정적 애플리케이션이므로 컨테이너화하지 않습니다. CloudFront는 Private S3의 정적 빌드만 제공하고, API는 별도 도메인의 ALB를 통해 Backend로 전달합니다. AI EC2에는 Public IP와 공개 포트를 두지 않습니다.

## 5. 네트워크와 외부 진입 경로

- VPC는 향후 확장을 위해 2개 AZ에 Public, Private App, Private Data Subnet을 만듭니다.
- Public Subnet에는 ALB와 NAT Gateway 1개만 둡니다. NAT 1개는 AZ 장애 시 외부 송신이 중단될 수 있는 의도적인 비용 절충입니다.
- Backend와 AI EC2는 Private App Subnet에 두고 Public IP와 SSH Inbound를 허용하지 않습니다.
- RDS는 Private Data Subnet에 두고 Public Access를 끕니다.
- ALB Security Group은 HTTPS만 받고 Backend Security Group은 ALB에서 오는 `8080`만 허용합니다.
- AI Security Group에는 인터넷 Inbound와 Backend Inbound를 열지 않습니다. AI Worker는 RDS의 작업을 가져가는 방식으로 동작합니다.
- RDS Security Group은 Backend·AI Security Group에서 오는 PostgreSQL `5432`만 허용합니다.
- S3 트래픽은 S3 Gateway Endpoint로 보내 NAT 데이터 처리 비용을 줄입니다.
- 운영 접근과 배포는 Session Manager와 Run Command를 사용합니다.

## 6. 컨테이너 구성 명세

| 구성요소 | 실행 위치 | 컨테이너 여부 | Port·통신 | 상태와 데이터 |
| --- | --- | --- | --- | --- |
| Next.js 정적 Frontend | S3 + CloudFront | 아니요 | HTTPS `443` | 빌드 결과만 S3에 저장합니다. |
| Spring Boot Backend | Backend EC2 | 예 | ALB → Host `8080` → Container `8080` | 상태를 로컬에 저장하지 않습니다. |
| Python AI Worker | AI EC2 | 예 | 외부 Port 없음 | RDS 작업을 가져와 S3 원본을 처리합니다. |
| PostgreSQL | RDS | 아니요 | Backend·AI → `5432` | 관리형 백업과 암호화를 사용합니다. |
| CloudWatch Agent | 각 EC2 Host | Host Agent | AWS API Outbound | 컨테이너 stdout과 Host 지표를 전송합니다. |

각 EC2의 Compose 프로젝트와 Network는 서로 독립적입니다. 다른 EC2의 컨테이너 이름을 Docker Network로 직접 찾을 수 없으므로 서비스 간 공유 상태는 RDS와 S3를 통해 전달합니다.

### Docker Compose 운영 원칙

- `restart: unless-stopped`와 애플리케이션 Health Check를 설정합니다.
- Backend는 CPU 1.0, Memory 1.5 GiB를 시작 상한으로 두고 AI는 CPU 1.5, Memory 2 GiB를 시작 상한으로 둡니다. 실제 샘플 처리 결과로 조정합니다.
- 애플리케이션 로그는 stdout·stderr로 출력하고 CloudWatch Agent가 수집합니다.
- POS 원본·정제 데이터와 DB 데이터는 EC2 Volume에 저장하지 않습니다.
- 파일 처리 임시 공간은 암호화된 EBS의 제한된 작업 경로를 사용하고 작업 종료 후 삭제합니다.
- Image와 Compose 파일은 Non-root 실행, Read-only Root Filesystem, 불필요한 Linux Capability 제거를 기본으로 합니다.

## 7. 파일 처리와 RDS 작업 전략

Backend가 AI를 동기 호출하면 큰 파일 처리 동안 요청 타임아웃과 장애 전파가 발생합니다. 초기 업로드량은 적으므로 SQS를 먼저 만들지 않고 RDS의 `processing_jobs` 테이블을 최소 작업 큐로 사용합니다.

1. Backend가 사용자·매장·확장자·크기 조건을 확인하고 만료 시간이 짧은 Presigned POST를 발급합니다.
2. 브라우저가 `raw/{store_id}/{upload_id}/`에 파일을 직접 업로드합니다.
3. 브라우저가 업로드 완료 API를 호출하면 Backend가 S3 `HeadObject`로 Object와 Metadata를 확인하고 `uploads`와 `processing_jobs`에 `PENDING` 작업을 생성합니다.
4. AI Worker는 트랜잭션과 `FOR UPDATE SKIP LOCKED`로 한 작업을 임대하고 상태를 `PROCESSING`으로 변경합니다.
5. AI가 파일 Signature, 필수 컬럼, 날짜·금액 형식, 개인정보 금지 컬럼을 다시 검사합니다.
6. 정상 데이터는 `processed/`와 RDS 주문·메뉴 테이블에 기록하고 작업을 `SUCCEEDED`로 바꿉니다.
7. 처리 가능한 일시 오류는 1분·5분·15분 간격으로 최대 3회 재시도합니다.
8. 형식 오류 또는 최대 재시도 초과 파일은 `quarantine/`으로 격리하고 `error_code`와 사용자용 오류 메시지를 저장합니다.

`processing_jobs`에는 `job_id`, `store_id`, `raw_object_key`, `status`, `attempt_count`, `lease_until`, `input_hash`, `processor_version`, `error_code`, `created_at`, `updated_at`을 저장합니다. `store_id + input_hash + processor_version`의 고유 조건으로 같은 처리 버전의 중복 적재를 막습니다.

다음 중 하나가 발생하면 RDS Polling을 SQS + DLQ로 교체합니다.

- 대기 작업이 100건 이상이거나 처리 시작 지연이 5분을 초과합니다.
- 재시도·실패 격리를 DB Polling으로 운영하기 어려워집니다.
- Worker를 여러 대로 늘리면서 DB Polling 부하가 측정됩니다.

## 8. S3 저장·보관 정책

Frontend와 업로드 데이터는 Bucket을 분리합니다. Upload Bucket은 Public Access Block과 Object Ownership의 Bucket owner enforced를 적용하고 Backend·AI IAM Role에 Prefix별 최소 권한만 부여합니다.

| 영역 | 보관 정책 | 이유 |
| --- | --- | --- |
| Frontend 이전 버전 | 30일 | 정적 배포 롤백 기간을 확보합니다. |
| `raw/` | 90일 | 분석 재현과 Processor 재실행 기간을 확보합니다. |
| `processed/` 파일 | RDS 적재 확인 후 30일 | 조회 기준은 RDS로 두고 중복 저장을 줄입니다. |
| `quarantine/` | 14일 | 오류 분석 후 불필요하거나 위험한 파일을 제거합니다. |
| 미완료 Multipart Upload | 7일 후 중단 | 실패한 Upload Part 비용을 제거합니다. |

모든 Object는 KMS로 암호화하고 TLS가 아닌 요청을 Bucket Policy로 거부합니다. 고객명·전화번호·주소·카드정보가 포함된 파일은 업로드 전에 제거하는 것이 원칙이며, 탐지 시 정상 처리하지 않고 격리합니다. 삭제 요청은 S3 Object와 RDS의 업로드·정제 데이터를 같은 `upload_id`로 찾아 함께 처리합니다.

## 9. RDS PostgreSQL과 Redis 판단

주문, 주문 품목, 메뉴, 업로드 이력, 작업 상태는 관계와 트랜잭션이 필요하고 월간 집계를 SQL로 수행합니다. 따라서 RDS PostgreSQL Single-AZ를 선택합니다. DB는 KMS 암호화, TLS 연결, 자동 백업 7일, Private Access를 적용하고 Backend와 AI에 별도 최소 권한 계정을 발급합니다.

Redis는 다음 사용 사례가 현재 확인되지 않아 제외합니다.

- 반복 조회가 RDS 병목이라는 측정 결과
- 여러 서버가 공유해야 하는 Session
- 분산 Lock 또는 짧은 수명의 실시간 상태
- Cache 무효화와 장애 시 원본 데이터 전략

Redis를 사용하지 않는 대신 인증은 Stateless하게 유지하고, 작업 상태는 RDS를 단일 기준으로 사용합니다.

## 10. Image, 환경변수, Secret 전략

- ECR Repository는 Backend와 AI를 분리합니다.
- 배포 Image는 `git-{full_sha}` Tag와 Image Digest로 식별합니다.
- Release가 확정되면 동일 Digest에 `v1.0.0` 같은 사람이 읽을 수 있는 Tag를 추가할 수 있습니다.
- `latest`는 어떤 Commit이 실행 중인지 확인하기 어려워 사용하지 않습니다.
- ECR Tag Immutability를 켜고 Untagged Image는 14일 후 삭제합니다. Release Tag와 최근 30개 Commit Image는 유지합니다.
- Region, Log Level, Bucket Name 같은 비민감 설정은 SSM Parameter Store에 저장합니다.
- DB Password와 외부 API Key는 Secrets Manager에 저장합니다.
- GitHub Actions는 Secret 값을 파일이나 Image에 넣지 않습니다. EC2 Instance Role이 실행 시점에 읽고 권한 `0600`의 임시 Secret 파일로 컨테이너에 Mount합니다.

## 11. 운영 전략과 관측

- CloudWatch Logs에서 Backend·AI 로그를 서비스·환경·Commit SHA로 구분합니다.
- ALB 5xx와 Target Unhealthy, Backend 응답시간, EC2 CPU·Memory·Disk·`CPUCreditBalance`, RDS CPU·Storage·Connection을 Alarm으로 만듭니다.
- `t3.medium`은 Burstable Instance이므로 AI 처리 중 CPU Credit 고갈 또는 지속 CPU 70% 초과가 관측되면 Compute Optimized 계열과 크기를 비교합니다.
- AWS Budget과 Cost Anomaly 알림을 클라우드 담당자 2명에게 전달합니다.
- EC2 OS Patch, Docker Log Rotation, EBS 사용량 점검을 주 1회 운영 체크리스트로 수행합니다.
- RDS 복구와 S3 Version 복구를 Release 1 데모 전에 다른 팀원이 1회 재현합니다.

## 12. 현재 구조의 장점과 한계

### 장점

- Backend와 AI의 자원·장애·배포 범위를 분리합니다.
- Docker Compose로 두 서버의 실행 구성을 코드로 재현합니다.
- 원본 파일, 정제 데이터, 실행 Image가 EC2 교체와 분리됩니다.
- 장기 AWS Access Key와 SSH 없이 배포할 수 있는 기반을 만듭니다.

### 감수하는 한계

- Backend EC2 장애 시 API가 중단되고 AI EC2 장애 시 새 분석이 지연됩니다.
- 각 서비스가 1대이므로 Rolling Update와 Auto Scaling을 제공하지 않습니다.
- RDS Single-AZ 장애와 NAT Gateway 단일 AZ 장애를 자동으로 우회하지 못합니다.
- RDS 작업 Polling은 작업량이 늘면 DB 부하와 재시도 운영 한계에 도달합니다.
- `t3.medium`의 CPU Credit은 긴 AI 연산에 적합하지 않을 수 있습니다.

이 한계를 문서화한 채 시작하고 실제 사용자, 작업 적체, 배포 중단, 장애 복구 목표가 현재 가정을 벗어날 때 다음 구조로 확장합니다.

## 13. 완료 기준

- [ ] Frontend가 CloudFront로 제공되고 S3 URL 직접 접근은 거부됩니다.
- [ ] 사용자가 Presigned POST로 익명화된 POS 파일을 Upload Bucket에 저장합니다.
- [ ] Backend가 작업을 생성하고 AI EC2가 정제 결과와 작업 상태를 RDS에 기록합니다.
- [ ] Backend·AI EC2와 RDS에 Public IP와 SSH Inbound가 없습니다.
- [ ] AI EC2는 외부 Inbound 없이 RDS와 S3를 통해 작업합니다.
- [ ] 원본·처리·격리 파일의 Lifecycle과 삭제 절차가 적용됩니다.
- [ ] 실행 중인 Backend·AI Image를 Commit SHA와 Digest로 확인할 수 있습니다.
- [ ] CloudWatch에서 API 오류, 작업 실패, EC2·RDS 상태, CPU Credit을 확인합니다.
- [ ] Redis, SQS, Kubernetes가 초기 환경에 존재하지 않습니다.

## 참고 자료

- [[프로덕트 백로그|Product‐Backlog]]
- [[Release 1 MVP 개발 계획|Release‐Planning]]
- [초기 MVP 구축 설계 및 서비스 선택 비교](https://www.notion.so/3c90a7a07586815aabc0c62f2429b6e1)
- [CloudFront에서 Private S3 접근을 위한 OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Amazon S3 보안 모범 사례](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Amazon RDS 보안 옵션](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/advanced-security.html)
