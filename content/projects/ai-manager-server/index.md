---
title: "AI Manager"
date: 2026-11-05
draft: false
summary: "채팅과 음성 통화의 기억을 함께 쓰며 루틴과 성장을 돕는 개인 AI 매니저 서버"
image : "/image/ai-manager-soopi.jpg"
techStack: ["Kotlin", "Spring Boot", "Spring Data JPA", "Flyway", "PostgreSQL", "Testcontainers", "Claude API", "Docker"]
categories: ["Projects"]
tags: ["Kotlin", "Spring Boot", "개인프로젝트"]
weight: 10
showToc: true
---

## 개요 📃

통화를 끊으면 내용이 사라지던 구조를 바꿔, 기억과 행동을 서버가 갖고 채팅과 음성 통화는 그것을 쓰는 입구가 되도록 만든 개인 AI 매니저 서버다. 대화가 끝나면 민감 정보를 걸러 기억과 요약을 추출하고, 말로 요청한 일은 공용 도구로 처리하며, 목표 진행과 주간 회고로 성장을 돕는다.

## Skills 🛠️

✦ Kotlin, Spring Boot, Spring Data JPA

✦ Flyway, PostgreSQL

✦ Claude API (Anthropic Java SDK)

✦ Testcontainers, GitHub Actions, Docker

## 주요 기능 ⚙️

✦ 공유 기억 — 채팅과 음성 통화가 같은 기억을 쓴다. 대화가 끝나면 민감 정보를 걸러 기억과 요약을 추출한다

✦ 도구 실행 — 말로 요청한 일을 공용 도구로 처리한다

✦ 성장 관리 — 목표 진행 상황을 기록하고 주간 회고를 돕는다

## 진행 상황 🚧

아직 개발 중이다. 2026년 10월에 시작해 Railway에 배포했고, 12월 초까지 PR 77개가 쌓였다. 만드는 과정에서 겪은 문제와 해결 과정은 회고 글로 정리하고 있다.

- [경고등을 껐더니 화재 감지기도 같이 꺼졌다]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-valid-type-annotation" >}})
- [캐시 지점만으로는 부족했다: 바뀌는 맥락을 뒤로 옮겨 채팅 턴 비용을 80% 줄였다]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-prompt-cache" >}})
- [첫 배포 날: 코드는 멀쩡한데 서버가 세 번 연달아 크래시했다]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-first-deploy" >}})
- [로그인 시도 제한의 두 가지 함정: 남이 나를 잠그는 문제와 동시 요청]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-login-rate-limit" >}})
- ["비밀번호는 저장하지 않습니다"는 기억에만 해당하는 말이었다]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-redact-sensitive-input" >}})
- [mock 테스트는 모두 통과했는데 실제 API는 400을 돌려줬다]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-system-message-400" >}})
- [프롬프트 캐시 80%, 기준선부터 다시 재서 82.6%를 확인했다]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-prompt-cache-remeasure" >}})
- [LLM 기억 추출을 숫자로 평가하기: 가상 통화 42개와 채점 도구]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-memory-eval" >}})
- ["고쳤다"는 내 주장을 다시 측정했더니 효과를 확인할 수 없었다]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-remeasure-claim" >}})
- [AI 코딩 에이전트와 일하며 내 몫이 된 것: 방향을 정하고, 측정하고, 사실과 추측을 가르는 일]({{< relref "/posts/retrospective/ai-manager-server/ai-manager-server-working-with-agent" >}})
