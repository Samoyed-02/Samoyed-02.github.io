---
title: "[Terraform 입문 #2] 프로젝트 구조와 주요 도구"
date: 2026-12-04
draft: false
summary: "Terraform 프로젝트의 디렉터리 구조와 핵심 블록, Core·Provider·Backend가 맞물리는 동작 구조, 기본 워크플로와 함께 쓰는 도구들을 정리했다."
image: "header.png"
categories: ["Backend & Tools"]
tags: ["Terraform", "IaC", "인프라"]
# 특정 글에서 목차를 끄고 싶다면 false로 지정 가능 (기본은 toml 설정을 따름)
showToc: true
---

## 들어가며

[1편]({{< relref "/posts/backend-tools/terraform-1" >}})에서는 IaC의 개념과 Terraform의 상태 관리 방식을 살펴봤습니다. 이번 글에서는 Terraform 프로젝트를 어떻게 구성하는지, 어떤 명령과 도구를 쓰는지 정리하겠습니다.

## 기본 디렉터리 구조

Terraform은 `.tf` 파일이 모인 디렉터리 단위로 동작합니다. 보통 역할별로 파일을 나눠 관리합니다.

```text
infra/
├── versions.tf         # terraform 버전, provider 버전 제약
├── providers.tf        # provider 설정 (리전, 인증 등)
├── main.tf             # 주요 리소스 선언
├── variables.tf        # 입력 변수 정의
├── outputs.tf          # 출력 값 정의
├── terraform.tfvars    # 변수 값 (민감 정보는 별도 관리)
├── modules/            # 재사용 가능한 모듈
├── .terraform/         # init 시 생성되는 플러그인 등 (Git 제외)
├── .terraform.lock.hcl # provider 버전 고정 파일 (Git 포함 권장)
└── terraform.tfstate   # 상태 파일 (Git 제외, 원격 backend 권장)
```

파일 이름은 자유지만, 이렇게 나누면 팀원이 구조를 빠르게 파악할 수 있습니다.

## 핵심 블록

| 블록 | 역할 | 예시 |
| --- | --- | --- |
| `terraform` | 필요한 Terraform 버전, provider, backend 설정 | `required_providers`, `backend "s3"` |
| `provider` | 대상 클라우드와 인증·리전 설정 | `provider "aws" { region = ... }` |
| `resource` | 만들고 관리할 인프라 리소스 | `resource "aws_instance" "web" { ... }` |
| `data` | 이미 존재하는 리소스 정보를 읽기만 함 | `data "aws_ami" "ubuntu" { ... }` |
| `variable` | 입력 값 | `variable "instance_type" { ... }` |
| `output` | 다른 곳에서 참조하거나 화면에 보여 줄 값 | `output "public_ip" { ... }` |
| `locals` | 코드 안에서 쓰는 중간 값 | `locals { env = "prod" }` |
| `module` | 여러 리소스를 묶은 재사용 단위 | `module "vpc" { source = "./modules/vpc" }` |

간단한 예시는 다음과 같습니다.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-northeast-2"
}

resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

## 동작 구조

Terraform은 크게 세 부분이 맞물려 동작합니다.

- **Core**: `.tf` 파일을 읽고, 리소스 간 의존 관계를 그래프로 만들고, plan을 계산합니다.
- **Provider**: AWS, GCP, Azure 같은 대상 서비스와 통신하는 플러그인입니다. Core가 provider를 통해 실제 API를 호출합니다.
- **State와 Backend**: 상태 파일을 어디에 저장할지 정합니다. 로컬 파일, S3 같은 원격 저장소, HCP Terraform 등을 선택할 수 있습니다.

![Terraform CLI(Core)가 .tf 파일, Registry, Backend, provider 플러그인과 연결된 구조](terraform_architecture.png)

개발자 워크스테이션의 CLI가 `.tf` 파일을 읽고, `init` 때 Registry에서 provider를 내려받습니다. state는 Backend에 읽고 쓰며, 실제 클라우드 API 호출은 provider 플러그인이 gRPC로 받아 처리합니다.

## 기본 워크플로

```bash
terraform init      # provider 다운로드, backend 초기화
terraform fmt       # 코드 포맷 정리
terraform validate  # 문법과 구조 검증
terraform plan      # 변경 계획 확인 (실제 변경 없음)
terraform apply     # 변경 사항 반영
terraform destroy   # 관리 중인 리소스 삭제
```

실무에서는 `plan` 결과를 PR에 남기고 리뷰한 뒤 `apply`하는 흐름이 많습니다. 1편에서 말한, 적용하기 전에 변경을 리뷰할 수 있다는 장점이 이 과정에서 실현됩니다.

## 주요 도구

### 공식 도구

- **Terraform CLI**: 위의 명령을 실행하는 핵심 도구입니다.
- **HCP Terraform** (구 Terraform Cloud): 원격 state, 팀 권한 관리, 정책 검사, PR 기반 실행을 제공하는 관리형 서비스입니다.
- **Terraform Registry**: provider와 module을 찾고 가져오는 공개 저장소입니다.
- **Terraform Enterprise**: 자체 서버에 설치하는 기업용 버전입니다.

### 보조 도구

| 목적 | 도구 | 설명 |
| --- | --- | --- |
| 코드 린트 | **TFLint** | provider별 잘못된 설정(예: 존재하지 않는 인스턴스 타입) 탐지 |
| 보안 스캔 | **Trivy**, **Checkov** | 공개 버킷, 열린 보안 그룹 같은 보안 문제 탐지 |
| 비용 예측 | **Infracost** | plan 결과를 바탕으로 월 예상 비용 계산 |
| 문서화 | **terraform-docs** | 모듈의 변수와 출력값을 README로 자동 생성 |
| 래퍼 | **Terragrunt** | 여러 환경의 설정 중복을 줄여 줌 |
| PR 자동화 | **Atlantis** | PR 코멘트로 `plan`과 `apply`를 실행 |
| 테스트 | **`terraform test`**(내장), **Terratest**(Go) | 모듈 동작을 자동으로 검증 |
| 오픈소스 포크 | **OpenTofu** | 라이선스 변경 이후 만들어진 MPL 기반 포크 |

이 생태계는 빠르게 바뀌므로, 도입하기 전에 각 프로젝트의 최신 상태를 한 번 확인하는 것이 좋습니다.

## 다른 IaC 도구와 비교

| 도구 | 특징 | 주로 쓰는 영역 |
| --- | --- | --- |
| **Terraform** | 멀티 클라우드, HCL, 상태 기반 | 인프라 프로비저닝 |
| **AWS CloudFormation** | AWS 전용, JSON/YAML | AWS 인프라 |
| **Pulumi** | 일반 프로그래밍 언어로 작성 | 인프라 프로비저닝 |
| **Ansible** | 에이전트 없이 동작, 설정 관리 중심 | 서버 구성(패키지 설치, 설정 파일 등) |

Terraform은 인프라를 만드는 데 강하고, Ansible은 만들어진 서버를 설정하는 데 강하다고 보면 이해하기 쉽습니다.

## 마무리

Terraform은 파일 구조와 블록만 익히면 기본 사용은 어렵지 않습니다. 다음으로는 실제 `.tf` 파일을 작성해 리소스를 만들고, `plan`과 `apply`를 실행해 보는 실습 글을 준비해 보겠습니다.
