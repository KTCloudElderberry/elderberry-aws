<div align="center">

# 🫐 elderberry-aws

**하이브리드 클라우드 기반 장애 진단 및 자동 복구 플랫폼 — AWS(Active) 사이트**

평소 쿠폰 발급 서비스를 운영하는 AWS 사이트를 **전부 코드로** 만들고 지웁니다.

![Terraform](https://img.shields.io/badge/Terraform-1.16-7B42BC?logo=terraform&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/Amazon%20EKS-1.36-FF9900?logo=amazoneks&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18%20(CNPG)-4169E1?logo=postgresql&logoColor=white)
![Karpenter](https://img.shields.io/badge/Karpenter-1.15-326CE5?logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions%20(OIDC)-2088FF?logo=githubactions&logoColor=white)

KT Cloud 인프라 과정 5회차 · 2차 심화 프로젝트 · 팀 엘더베리

</div>

---

## 📌 한눈에 보기

| 항목 | 내용 |
|---|---|
| 역할 | 평소 서비스를 처리하는 **Active 사이트** (장애 시 온프렘 Standby로 전환) |
| 리전 | `ap-northeast-2` (서울), AZ **2a · 2c** 이중화 |
| 클러스터 | Amazon EKS 1.36, 관리형 노드 2대 + Karpenter 확장 노드 |
| 데이터베이스 | CloudNativePG(PostgreSQL) Primary·Standby **동기 복제**, 온프렘으로 **비동기 복제** |
| 백업 | Barman Cloud 플러그인 → S3 (WAL 연속 보관) |
| 사이트 연결 | Tailscale (AWS ↔ 온프렘 ↔ kt cloud 관제) |
| 사용자 진입 | Cloudflare → ALB(HTTPS) → 쿠폰 앱 |
| 배포 | 인프라는 Terraform, 앱은 kt cloud의 Argo CD(GitOps) |

## 🏗️ 아키텍처

<p align="center">
  <img src="docs/images/architecture.jpg" alt="엘더베리 하이브리드 클라우드 아키텍처" width="900">
</p>

- **평소:** Cloudflare → ALB → 2a·2c 쿠폰 앱 → Primary DB
- **관제:** kt cloud의 Prometheus·Blackbox exporter가 양쪽 사이트를 감시하고, 진단 엔진과 복구 엔진이 Discord로 관리자에게 알림
- **AZ 장애:** CNPG가 다른 AZ의 Standby를 자동 승격 (데이터 유실 없음)
- **사이트 장애:** Cloudflare가 온프렘으로 전환하고, 온프렘 Replica가 Primary로 승격

## 📁 레포 구조

Terraform 코드를 **수명에 따라 세 층**으로 나눴습니다. 비용이 드는 리소스만 매일 지우고, 상태와 권한은 남겨 둡니다.

```text
elderberry-aws/
├── bootstrap/            # ① Terraform 상태 저장 S3 (처음 한 번만)
├── global/               # ② 계속 유지하는 계정 단위 리소스
│   ├── main.tf           #    GitHub OIDC + plan 전용 IAM 역할
│   ├── cnpg_backup.tf    #    DB 백업 S3 버킷 (암호화·공개 차단·버전 관리)
│   ├── acm.tf            #    HTTPS 인증서 (Cloudflare DNS 검증)
│   └── recovery-engine.tf#    복구 엔진 전용 최소 권한 IAM 사용자
├── daily/                # ③ 매일 만들고 지우는 본체 인프라 (💰)
│   ├── network.tf        #    VPC, 서브넷 2a·2c, NAT 2개, S3 Gateway Endpoint
│   ├── eks.tf            #    EKS, 관리형 노드 그룹, 애드온, Access Entry
│   ├── karpenter.tf      #    Karpenter (IAM·SQS·EventBridge)
│   ├── cnpg.tf           #    DB 백업용 Pod Identity
│   ├── tailscale.tf      #    Tailscale 서브넷 라우터 EC2 (AZ별 1대)
│   └── fis.tf            #    AWS FIS 장애 주입 실험 템플릿 4종
├── k8s/                  # 클러스터 안에 적용하는 매니페스트·Helm 값
│   ├── database/         #    CNPG 클러스터, 백업 대상, Tailscale 노출
│   ├── karpenter/        #    NodePool·EC2NodeClass
│   ├── recovery-engine/  #    복구 엔진 RBAC(조회 전용), 쓰기 검증 테이블
│   ├── monitoring/       #    Prometheus Agent (→ kt cloud)
│   ├── cnpg/  descheduler/  argocd/
├── scripts/              # 운영 스크립트
└── .github/workflows/    # PR마다 terraform plan
```

## 🔐 보안 원칙

> **코드에는 비밀이 없고, 권한은 최소로, 변경은 PR로만**

- **공개 레포 보호:** `*.tfstate`, `*.tfvars`, `*.tfbackend`는 Git에서 제외합니다. 계정 ID는 코드에 쓰지 않고 실행할 때 조회합니다.
- **키 없는 CI:** GitHub Actions는 액세스 키 대신 **OIDC 임시 권한**으로 AWS에 접속하고, plan 전용(읽기) 역할만 씁니다.
- **최소 권한:** 복구 엔진은 상태 조회와 노드 그룹 크기 변경만 할 수 있고, 지정한 출발지 IP에서만 허용됩니다. 쿠버네티스 안에서도 조회 전용 RBAC만 가집니다.
- **비밀 값 입력:** 토큰과 키는 `read -rs`로 입력해 터미널 기록에 남기지 않습니다.

## 🚀 사용 방법

### 1. 처음 한 번

```bash
terraform -chdir=bootstrap init && terraform -chdir=bootstrap apply
terraform -chdir=global init -backend-config=backend.s3.tfbackend && terraform -chdir=global apply
```

### 2. 클러스터 만들기

```bash
terraform -chdir=daily init -backend-config=backend.s3.tfbackend
terraform -chdir=daily apply
bash scripts/bootstrap-cluster.sh   # Helm 차트·매니페스트 설치 (버전 고정)
```

### 3. 매일 운영 (비용 절감)

| 스크립트 | 언제 | 하는 일 |
|---|---|---|
| `scripts/morning-start.sh` | 아침 | 온프렘이 Primary인지 먼저 확인(split brain 방지) → 노드 2대 → CNPG → DB → 쿠폰 앱 |
| `scripts/night-stop.sh` | 저녁 | Karpenter 노드 정리 → DB 동면(hibernation) → 노드 0대. 디스크는 유지 |

### 4. 완전히 지우기

```bash
bash scripts/teardown-cluster.sh    # Terraform이 모르는 ALB·EBS·Tailscale 기기 먼저 정리
terraform -chdir=daily destroy
```

> ⚠️ `teardown-cluster.sh`를 건너뛰면 ALB와 EBS가 남아 VPC 삭제가 실패하고 요금이 계속 나갑니다.

## 🧪 검증 결과

| 시험 | 방법 | 결과 |
|---|---|---|
| **AZ 장애 (Primary AZ 전원 손실)** | AWS FIS로 2c 노드 강제 종료 | 자동 승격 **99초**, 서비스 복구 **약 1분 55초(RTO)**, 완료된 발급 **유실 0건(RPO 0)** |
| **파드 자동 확장 (HPA)** | 쿠폰 API에 반복 부하 | 약 15~20초 만에 파드 **2 → 4개**, 종료 5분 뒤 2개로 복귀 |
| **노드 자동 확장 (Karpenter)** | 자리가 없는 파드 배포 | 약 31초 만에 노드 2대 Ready, 비면 약 2분 뒤 **자동 삭제** |
| **사이트 장애** | FIS로 Private 서브넷 전체 차단 + 노드 그룹 fencing | 복구 엔진과 연동해 시험 |

## 🧰 기술 스택

| 구분 | 기술 | 선정 이유 |
|---|---|---|
| IaC | Terraform | 인프라를 코드로 재현·검토 |
| Network | VPC · NAT Gateway · S3 Gateway Endpoint | 2개 AZ 분산, DB 격리, 백업 트래픽 NAT 비용 절감 |
| Load Balancer | Application Load Balancer | AZ 간 트래픽 분산, 헬스체크 |
| Orchestration | Amazon EKS | 관리형 K8s, 온프렘과 같은 방식으로 배포 |
| Autoscaling | HPA · Karpenter | 파드와 노드를 필요한 만큼만 자동 증감 |
| Database | PostgreSQL · CloudNativePG | 쿠폰 트랜잭션 정합성, 복제·자동 failover를 선언형으로 |
| Backup | Amazon S3 · Barman Cloud | 클러스터와 분리된 백업 보관 |
| 장애 실험 | AWS FIS | 실제 장애를 일으켜 RTO·RPO 측정 |

## 👥 팀 엘더베리

| 파트 | 담당 |
|---|---|
| **AWS (이 레포)** | 김태현 |
| 온프렘 · Tailscale · Cloudflare (PM) | 고준석 |
| 복구 엔진 | 김영배 |
| 진단 엔진 | 박재영 |
| CI/CD · Argo CD | 이경현 |
| 모니터링 | 김채원 |
