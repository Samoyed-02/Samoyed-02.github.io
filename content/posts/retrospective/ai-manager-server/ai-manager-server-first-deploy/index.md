---
title: "[AI Manager] 첫 배포 날: 코드는 멀쩡한데 서버가 세 번 연달아 크래시했다"
date: 2026-11-07
draft: false
summary: "Railway 첫 배포에서 서버가 환경 변수 문제로 세 번 크래시했고, 화면은 Active인데 실제로는 502였다. 로그의 마지막 Caused by로 원인을 하나씩 찾았고, 위조한 X-Forwarded-For 요청으로 프록시 신뢰 설정을 직접 검증했다."
image: "header.png"
categories: ["Retrospective"]
tags: ["배포", "인프라", "트러블슈팅", "SpringBoot", "개인프로젝트"]
# 특정 글에서 목차를 끄고 싶다면 false로 지정 가능 (기본은 toml 설정을 따름)
showToc: true
---

## 배경

AI Manager 서버(Spring Boot 4, Kotlin)를 Railway에 처음 배포했다. DB는 Railway의 PostgreSQL이고, 헬스체크(`/actuator/health`)와 재시작 정책은 저장소의 `railway.json`에 두었다. 로그인은 비밀번호 해시(`APP_PASSWORD_HASH`)와 TOTP 비밀값(`APP_TOTP_SECRET`)을 환경 변수로 받는다. 둘 다 형식이 틀리면 서버가 아예 뜨지 않도록 기동할 때 검사한다.

## 문제: 빌드는 성공, 기동은 실패

빌드는 처음부터 성공했다. 그런데 앱이 약 12초마다 재시작을 반복했고, 공개 주소는 502를 돌려줬다.

```
{"status":"error","code":502,"message":"Application failed to respond"}
```

Deploy Logs에는 긴 스택이 찍혔지만, 처음에 본 부분은 중간에서 잘려 있었다.

```
Error creating bean with name 'webConfig' ... Unsatisfied dependency expressed through constructor parameter 3:
Error creating bean with name 'authService' ...: Unexpected exception during bean creation
```

## 시도: 마지막 Caused by를 찾는다

스택에서 진짜 원인은 맨 아래의 `Caused by`에 있다. 로그 필터에 `Caused by`를 넣어 원인을 하나씩 찾았다. 원인은 세 번 바뀌었다.

| 순서 | 마지막 `Caused by` | 원인과 조치 |
|---|---|---|
| 1 | `Could not resolve placeholder 'APP_TOTP_SECRET'` | 변수가 서비스에 전달되지 않았다. 추가하고 재배포했다 |
| 2 | `APP_PASSWORD_HASH must be a bcrypt hash` | 값의 형식이 틀렸다. 해시를 다시 만들어 넣었다 |
| 3 | `APP_TOTP_SECRET must be a base32 secret of at least 80 bits` | 값의 형식이 틀렸다. 값을 다시 넣었다 |

세 번째를 고친 재배포에서 헬스체크가 200 `{"status":"UP"}`을 돌려줬다.

두 값 모두 복사하면서 따옴표나 공백까지 같이 넣었던 것 같다. 변수 값에는 글자 하나라도 더 들어가면 형식 검사에서 바로 걸린다.

### 알게 된 것

- **설정 오류는 한 번에 하나씩 드러난다.** 생성자에서 `@Value`를 먼저 풀고, 그다음 `init`에서 해시와 TOTP를 순서대로 검사한다. 그래서 앞의 값을 고쳐야 다음 오류가 보인다.
- **메시지로 종류를 구분할 수 있다.** 변수가 없으면 `Unexpected exception during bean creation`, 값이 틀리면 `Constructor threw exception`이 찍혔다.
- **Flyway는 로그인 설정 검사보다 먼저 돈다.** 크래시 로그에 이미 `Current version of schema "public": 10`이 찍혀 있었다. 서버가 뜨지 못해도 마이그레이션은 적용될 수 있다. 데이터를 지우는 마이그레이션이 있다면, 첫 기동 전에 확인해야 한다.
- **상태 표시만 믿으면 안 된다.** 재시작을 반복하는 동안 Railway 화면은 `Active`, `Online`이었다. 실제 상태는 로그와 공개 주소로 확인했다.
- **안내 문구를 버리면 실패도 버려진다.** 해시를 만드는 명령의 표준 오류를 `2>/dev/null`로 버리면, 실패했을 때 오류 메시지도 보이지 않는다. 결과는 형식 검사로 확인해야 한다.

## 배포 뒤: 외부 접근이 막혔는지 직접 확인

서버가 뜬 뒤 토큰 없이 공개 주소로 요청을 보내 막혀 있어야 할 곳을 확인했다.

| 확인 항목 | 결과 |
|---|---|
| `/actuator/health` | 200, 세부 정보 없음 |
| 토큰 없이 `/tasks`, `/memories`, `/tools`, `/chat`, `/auth/sessions` | 모두 401 |
| 가짜 Bearer 토큰 | 401 |
| 그 밖의 actuator 9개 (`/actuator/env`, `/actuator/heapdump` 등) | 모두 401 |
| 모르는 출처의 CORS preflight | 403 |
| `http://` 접속 | `https://`로 301 |

## 프록시 헤더를 믿어도 될까

로그인 시도 제한은 IP별로 센다. 그런데 Railway 뒤에서는 서버가 보는 접속 주소가 프록시 주소라, 사용자 IP를 알려면 `X-Forwarded-For` 헤더를 읽어야 한다. 문제는 이 헤더를 클라이언트가 위조할 수도 있다는 것이다. 위조가 통하면 IP를 바꿔 가며 시도 제한을 피할 수 있다.

그래서 헤더를 믿는 설정(`APP_TRUST_FORWARDED_FOR=true`)으로 재배포하고, 위조한 헤더를 붙여 틀린 로그인을 보냈다.

```sh
curl -H 'X-Forwarded-For: 203.0.113.9' -H 'Content-Type: application/json' \
  -d '{"password":"wrong-password-000","totp":"000000","deviceName":"확인"}' https://<server>/auth/login
```

`203.0.113.9`는 문서 예시용으로 예약된 주소다. 로그의 로그인 실패 기록에 어떤 IP가 찍히는지 봤다.

| 시도 | HSTS 헤더 | 로그의 `ip=` | 해석 |
|---|---|---|---|
| 1차 | 없음 | `100.64.0.14` (내부 주소) | 설정이 아직 적용되지 않은 배포가 응답했다 |
| 2차 | `max-age=31536000` | 실제 접속 IP | Railway가 헤더를 실제 IP로 덮어쓴다 |

1차 결과는 헷갈렸다. 위조 값도 실제 IP도 아닌 내부 주소였다. 이 서버는 헤더를 믿는 설정일 때만 HTTPS 응답에 HSTS 헤더를 붙이는데, 1차에는 그 헤더가 없었다. 그래서 설정이 적용되지 않았다고 판단했고, 적용된 2차에서 결론을 냈다.

위조한 값은 두 번 모두 찍히지 않았다. 헤더를 믿는 설정을 유지했다. 이제 시도 제한이 사용자 IP별로 동작하고, HTTPS 응답에 HSTS가 붙는다. 배포 체크리스트에도 "HSTS 헤더로 적용 여부를 확인한다", "내부 주소가 나오면 아직 적용되지 않은 것이다"를 추가했다.

## 해결하지 못한 것

- 앱이 뜨지 못했는데 화면이 `Active`였던 이유는 모른다. 헬스체크 설정이 그 배포에 적용되지 않았을 수 있다.
- 한동안 502 대신 응답 자체가 없었던 구간이 있었다. 당시 Railway 화면에 접속 장애 공지가 있었지만 관련 여부는 모른다.

## 배운 점

- **긴 스택에서는 마지막 `Caused by`부터 본다.**
- **기동할 때 설정을 검사하는 것은 옳았다.** 틀린 값으로 떠서 런타임에 로그인이 실패하는 것보다, 뜨지 않고 이유를 말해 주는 편이 원인을 찾기 쉬웠다.
- **화면이 아니라 요청으로 확인한다.** 상태 표시, 설정 적용 여부, 프록시 동작을 모두 실제 요청과 응답 헤더로 확인했다.
- **보안 가정은 운영에서 검증한다.** "프록시가 헤더를 덮어쓸 것이다"는 문서를 믿는 대신 위조 요청 한 번으로 확인할 수 있었다.
