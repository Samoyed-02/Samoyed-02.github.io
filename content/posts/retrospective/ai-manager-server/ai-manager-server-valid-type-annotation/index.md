---
title: "[AI Manager] 경고등을 껐더니 화재 감지기도 같이 꺼졌다"
date: 2026-11-05
draft: false
summary: "List<@Valid T>로 옮기자 HV000271 경고와 함께 발화 검증도 사라졌다. Kotlin 컴파일 옵션 하나가 빠져 있었다."
categories: ["Retrospective"]
tags: ["Kotlin", "Spring Boot", "Validation", "트러블슈팅", "개인프로젝트"]
# 특정 글에서 목차를 끄고 싶다면 false로 지정 가능 (기본은 toml 설정을 따름)
showToc: true
---

실제 Docker 이미지로 서버를 띄워 점검하던 중이었다. 기동 로그에 경고가 한 줄 떠 있었다.

```text
HV000271: Using `@Valid` on a container (java.util.List) is deprecated.
You should apply the annotation on the type argument(s). Affected element: turns
```

<!-- TODO: 이 경고를 처음 봤을 때 실제로 든 생각 한두 줄 -->

서버는 잘 돌아갔다. 다만 이 경고가 가리키는 `turns`는 통화 기록을 받는 API의 핵심 필드라서, 나중에 지원이 빠지면 발화 검증이 사라질 수 있었다. 그래서 고치기로 했다.

## 감지기는 어디에 달려 있었나

AI Manager는 채팅과 음성 통화의 기억을 함께 쓰는 개인 AI 매니저 서버다. 통화가 끝나면 클라이언트가 받아 적은 기록을 `POST /voice/calls`로 보내고, 서버는 이걸 대화로 저장한다.

이때 잘못된 값을 걸러 주는 게 DTO 검증이다. 건물의 화재 감지기와 비슷하다. 평소에는 있는지도 모르다가, 이상한 값이 들어올 때만 울린다.

```kotlin
data class VoiceTurn(
    @field:Pattern(regexp = "user|assistant", message = "user 또는 assistant만 가능합니다")
    val role: String,

    @field:NotBlank(message = "비어 있을 수 없습니다")
    @field:Size(max = MAX_CALL_TURN_TEXT, message = "최대 {max}자까지 입력할 수 있습니다")
    val text: String,
)

data class VoiceCallRequest(
    val startedAt: OffsetDateTime,
    val endedAt: OffsetDateTime? = null,

    @field:Size(min = 1, max = MAX_CALL_TURNS, message = "발화는 {min}~{max}개여야 합니다")
    @field:Valid
    val turns: List<VoiceTurn>,
)
```

`HV000271`은 말하자면 점검 표시등이었다. 감지기가 동작은 하지만 설치 위치가 구식이니, `List` 전체가 아니라 그 안의 타입 인자로 옮기라는 뜻이다.

## 시키는 대로 옮겼더니

경고가 말한 대로 `@Valid`를 옮겼다.

```kotlin
@field:Size(min = 1, max = MAX_CALL_TURNS, message = "발화는 {min}~{max}개여야 합니다")
val turns: List<@Valid VoiceTurn>,
```

컴파일은 통과했고 테스트 로그에서 `HV000271`도 사라졌다. 그런데 기존 테스트 하나가 실패했다.

이 테스트는 일종의 소방 훈련이다. `role`이 `system`인 발화를 일부러 보내고, 400으로 막히는지 확인한다. 결과는 이랬다.

```text
VoiceCallApiTest
jakarta.servlet.ServletException: Request processing failed:
org.springframework.dao.DataIntegrityViolationException: could not execute statement
[ERROR: new row for relation "messages" violates check constraint "messages_role_check"
```

감지기가 울리지 않았다. 요청은 검증을 그대로 지나 DB까지 갔고, `messages` 테이블의 체크 제약에 걸려서야 멈췄다.

`role`은 DB 제약이라도 있었으니 500 오류로 멈췄다. `text`는 사정이 달랐다. 이 값이 저장되는 `content` 컬럼은 `not null` 제약뿐이라, 공백 문자열을 막을 곳이 없었다.

![화재 감지기 비유로 본 세 단계. 1번은 구식 위치라 경고등이 켜져 있지만 감지기는 동작한다. 2번은 경고대로 옮겨 경고등은 꺼졌지만 전선이 끊겨 감지기가 동작하지 않는다. 3번은 컴파일 옵션으로 전선을 연결해 경고등이 꺼진 채 감지기도 동작한다.](detector.png)

## 전선이 이어져 있지 않았다

Bean Validation은 실행 중에 리플렉션으로 어노테이션을 읽는다. 그러니 소스 코드에 `@Valid`가 있어도 바이트코드에 남지 않으면 검증기 눈에는 없는 것이나 마찬가지다. 감지기를 새 자리에 달았는데 전선을 잇지 않은 상황이다.

사실 이 가능성은 수정 전에 Claude Code와 계획을 검토하면서 적어 두었다. Kotlin이 타입 인자의 어노테이션을 바이트코드에 남기지 않으면 경고만 사라지고 검증도 빠질 수 있으니, 그때는 컴파일 옵션을 추가하자는 내용이었다. 덕분에 어디부터 볼지는 알고 있었다.

전선 역할을 하는 옵션은 한 줄이다.

```kotlin
kotlin {
    compilerOptions {
        freeCompilerArgs.addAll("-Xjsr305=strict", "-Xannotation-default-target=param-property")
        // List<@Valid T>처럼 타입 인자에 붙인 어노테이션을 바이트코드에 남긴다. 없으면 목록 원소 검사가 조용히 빠진다
        freeCompilerArgs.add("-Xemit-jvm-type-annotations")
    }
}
```

옵션을 켜자 테스트 171개가 모두 통과했고, 로그에 `HV000271`도 없었다. 컴파일된 클래스를 `javap -v`로 보면 필드의 타입 인자에 `@Valid`가 남아 있다.

```text
RuntimeVisibleTypeAnnotations:
  0: #11(): FIELD, location=[TYPE_ARGUMENT(0)]
    jakarta.validation.Valid
```

옵션을 켜기 전의 바이트코드를 직접 비교해 보지는 않았다. 옵션 유무에 따라 테스트 결과가 달라진 것을 보고 원인을 판단했다.

## 훈련을 하나 더 추가했다

기존 훈련은 `role`만 확인하고 있었다. 그래서 공백을 막을 DB 제약이 없는 `text`도 확인하도록 테스트를 하나 늘렸다. 두 번째 발화의 `text`를 공백으로 보내고 400이 나오는지 본다. 목록의 뒤쪽 원소까지 검사되는지도 함께 확인할 수 있다.

```kotlin
post("""{"startedAt":"2026-11-03T12:30:00Z","turns":[{"role":"user","text":"안녕"},{"role":"assistant","text":" "}]}""").andExpect {
    status { isBadRequest() }
    jsonPath("$.fields['turns[1].text']") { exists() }
}
```

돌이켜 보면 로그만 봤을 때는 2번 그림의 상태도 고친 것처럼 보였다. 경고는 사라졌고, 컴파일도 통과했으니까. 그 차이를 드러낸 건 잘못된 값을 일부러 넣어 보는 테스트였다.
