---
title: "Django에서 DDD로: Kotlin + Spring 마이그레이션"
subtitle: "레거시 Django 구조를 DDD + Event 기반으로 재설계"
date: 2025-09-15
image: images/django-to-kotlin-spring/thumbnail.png
meta_image: static/images/django-to-kotlin-spring/thumbnail.png
description:
  - "Django 기반 레거시를 Kotlin + Spring으로 옮기며 DDD와 이벤트 기반 구조로 재설계한 경험"
  - "설계(Event 도출, Aggregate)와 Axon 기반 구현, 트랜잭션·운영 측면에서의 시행착오"
tags:
  - DDD
  - Kotlin
  - SpringBoot
  - Axon
  - EventSourcing
categories:
  - backend
  - architecture
  - migration
---

## 들어가며

---

&nbsp;&nbsp;&nbsp;최근 Django 기반 레거시 시스템의 일부를 Kotlin + Spring Boot로 마이그레이션했다.  
단순한 언어 전환이 아니라, **DDD + 이벤트 기반 구조로 재설계하는 작업**이었다.

프로젝트가 어느 정도 마무리되면서, 진행하면서 경험한 내용을 정리해보려 한다.

- Django 구조에서 한계였던 점
- DDD를 적용하면서 설계가 어떻게 바뀌었는지
- 이벤트 기반 구조로 전환하며 얻은 것과 어려웠던 점

### 왜 Kotlin + Spring Boot?

&nbsp;&nbsp;&nbsp;기존 레거시는 Django 기반 API 서버로 운영되고 있었다. Django는 생산성과 빠른 개발이라는 장점이 있다. 하지만 도메인이 커지면서 아래와 같은 문제가 드러났다.

1. 비즈니스 로직의 파편화 및 중복
    - Django ORM은 모델과 DB가 직접 맞닿는 Active Record 패턴이다. 모델이 스키마에 묶이면서 유스케이스 단위로 응집하기 어렵고, 실제 도메인과 모델이 1:1로 매핑되지 않는 경우가 많아졌다. 서비스 로직이 복잡해지며 로직이 여기저기 흩어지고 중복되었다.
    - 회사 내부 컨벤션으로 어느정도 보완하였지만, 여전히 “비즈니스가 로직이 어디에 모여 있는지”를 한눈에 파악하기는 어려웠다.
2. 복잡한 레거시 로직
    - 스타트업 특성상 빠르게 피처를 내야 했고, 컨벤션 이전에 다양한 스타일로 쌓인 코드가 섞여 있었다. 그 코드를 다시 재사용하는 일이 잦아지면서 복잡도가 누적됐다.
3. 확장성 및 성능
    - 데이터를 DB 구조 중심으로만 끌고 가다 보니 관련 테이블이 늘고, 조회 시 조인이 잦아졌다. 성능과 가독성이 함께 나빠졌다.
    - 핵심 도메인 코드에 의존하는 코드가 많아지면서 모듈 간 경계도 흐려졌다.

&nbsp;
&nbsp;&nbsp;&nbsp;그래서 팀은 DDD로 도메인을 다시 세우자는 쪽으로 방향을 잡았다. **언어나 프레임워크가 DDD를 막는다고 단정하기는 어렵지만**, 우리 팀 상황에서는 컨벤션만으로는 한계가 분명했고, 정적 타입·계층 나누기·트랜잭션 경계를 코드로 표현하기에 Kotlin과 Spring 생태계가 더 맞다고 판단했다. 비즈니스도 어느 정도 안정권에 들어와, “빠른 개발”보다 “안정적 운영과 명확한 도메인” 쪽 무게가 커진 시점이었다. Kotlin + Spring Boot를 고른 이유는 정리하면 다음과 같다.
- 정적 타입과 명확한 패키지·계층 구조
- 도메인 중심 설계를 코드 구조로 옮기기 쉬운 관례
- 도메인 중심 설계를 코드 구조로 옮기기 쉬운 convention
- 트랜잭션과 경계를 선언적으로 다루기 좋음
- 레퍼런스와 생태계가 넓음
- LLM 으로 생산성 보완

## 설계

---

&nbsp;&nbsp;&nbsp;개발에 앞서 회사 비즈니스 로직을 다시 정리할 필요가 있었다. 더 이상 쓰이지 않는 코드도 있었고, 비교적 최근에 합류한 팀원은 전체 코드 구조를 아직 다 파악하지 못한 상태였다. 전원이 약 한 달간 코드를 따라가며 도메인에서 일어나는 **이벤트를 도출**하는 방식으로 시작했고, 도출된 이벤트를 바탕으로 Entity와 Value Object를 정의한 뒤, 응집도가 큰 단위끼리 묶어 Aggregate로 잡았다. Bounded Context의 경우 실제 배포 모듈 단위로 사용 예정이라, 팀 규모를 감안해 지나치게 잘게 쪼개지는 않기로 했다.

&nbsp;&nbsp;&nbsp;처음에는 DDD 용어와 흐름에 러닝 커브가 있었다. 다만 코드 레벨에서 나오는 이벤트를 하나씩 정리하다 보니 Entity·Value Object 매핑이 자연스럽게 잡혔고, Aggregate 정의까지 속도가 붙었다. 흩어져 있던 로직이 엔티티나 값 객체 단위로 모이면서, **도메인을 중복 없이 정리할 수 있었다.**

## 구현

---

&nbsp;&nbsp;&nbsp;팀원 모두가 Kotlin + SpringBoot 프로젝트가 모두 처음이라 관련 레퍼런스를 찾아보거나 인터넷 강의를 같이 들으며, 프로젝트 셋업을 해보고 간단한 기능을 만들어보면서 기본적인 토대를 만들었다. 프로젝트 구조는 아래와 같다.
```bash
eventsourcing/
├── common/              # 공통 설정 (Axon·Kafka·Jackson·암호화)
├── <도메인>/            # Bounded Context별 도메인 구현 모듈
│   └── src/main/kotlin/<도메인>/
│       ├── aggregate/    # Domain
│       ├── application/  # Port, Service
│       └── adapter/      # Adapter
│           └── inbound/     
│           └── outbound/     
├── <도메인>-api/        # 해당 도메인의 Command·Event·DTO 정의
│   ⋮                    # 도메인이 늘면 (<도메인>, <도메인>-api) 쌍이 추가된다
└── admin/               # 운영 어드민 (DLQ 재처리, 조회)
```
&nbsp;&nbsp;&nbsp;프로젝트는 Gradle 멀티모듈로 구성했고, 크게 세 부분으로 나뉜다.

- `common` — Axon·Kafka·Jackson·암호화 등 **공통 설정**을 모아 둔 모듈
- `<도메인>` — 각 Bounded Context의 **도메인 구현 모듈** (Aggregate, Command/Event Handler, Projection)
- `<도메인>-api` — 해당 도메인의 **Command·Event·DTO 정의만 담은 라이브러리 모듈**
- `admin` — 운영용 어드민 (DLQ 재처리, 데이터 조회등)

&nbsp;
&nbsp;&nbsp;&nbsp;`-api` 모듈을 따로 뗀 이유는 Axon이 메시지(Command·Event) 기반으로 동작하기 때문이다. 이벤트를 발행하는 쪽, 소비하는 쪽, 어드민까지 여러부분에서 공유한다. 모듈 전체에 의존하게 두면 결합도가 올라가서, 별도로 정의만 담은 `-api` 모듈을 두었다. 이때 `-api`의 정의들이 `common`을 사용하는데, 이때 `common`을 `implementation`으로 두면 `-api`를 쓰는 쪽에서는 `common`을 참조하지 않는다. 그래서 `api(project(":common"))`로 선언해, `-api`만 의존해도 `common`까지 의존성이 전이되도록 하였다.

&nbsp;&nbsp;&nbsp;프로젝트 셋업을 마치고 설계에서 도출한 이벤트와 Aggregate를 실제 코드로 옮기기 시작했다. 프레임워크는 [Axon](https://www.axoniq.io/)을 선택했다. 프레임워크를 선택한 가장 큰 이유는 **이벤트 소싱을 직접 구현하는 부담**이었다. 이벤트 저장·재생, Command/Event/Query 분리, Projection 같은 플로우를 처음부터 직접 작성하는 것이 결국 생산성에 발목을 잡을 것이라 생각했기 때문이다. 팀 전원이 Kotlin·Spring도 이벤트 소싱도 처음이었던 만큼, 러닝커브가 있더라도 검증된 프레임워크를 공부하며 빠르게 적용해보는 편이 낫다고 판단했다.

&nbsp;&nbsp;&nbsp;실제로 Axon은 필요한 기능을 폭넓게 제공했다. Aggregate·Command/Event/Query 버스·Event Store는 물론이고, 이벤트 리플레이, Saga, DLQ, AxonIQ Console 모니터링까지 운영 기능 상당수를 프레임워크 안에서 이미 기능으로 제공하고 있었다.

&nbsp;&nbsp;&nbsp;전체 코드 흐름을 보면 아래와 같다.

```text
1. Inbound (REST or Kafka)
        ↓
2. Service (UseCase)
        ↓
3. Command (Handler)
        ↓
4. Aggregate (Create · Read · Update)
        ↓
5. Event Store (Axon Server)
        ↓
6. Outbound (Projection · 비동기)
```

&nbsp;
&nbsp;&nbsp;&nbsp;API나 Kafka를 통해 들어온 요청을 Service Layer에서 Command로 생성하고, 해당 Command는 검증 후 도메인 Layer의 Aggregate로 전달된다. Aggregate는 로직을 처리한 뒤 결과를 이벤트로 발행해 Event Store에 저장하며, 이때 해당 이벤트가 Aggregate 자신의 상태도 갱신한다. 저장된 이벤트는 이를 구독하는 Projection이 받아 Read Model을 갱신(비동기)하는 구조다.

### 레거시와의 공존

&nbsp;&nbsp;&nbsp;가장 현실적인 제약은 레거시 Django를 당장 내릴 수 없다는 점이었다. 그래서 마이그레이션 기간 동안 두 시스템이 동시에 돌아가는 구조를 전제로 잡았다. 레거시에서 발생한 도메인 변경을 Kafka로 흘려보내면, 새로운 시스템에 반영하는 방향으로 잡았다.

&nbsp;&nbsp;&nbsp;여기서 세 가지를 고민해야 했다.

1. **이벤트 발행** — 정석대로라면 Outbox 테이블로 비즈니스 트랜잭션과 메시지 적재를 한 트랜잭션에 묶는 방법이 있다. 실제로 프로토타입까지 만들어 테스트해봤지만, 우리 규모에서는 과하다고 판단했다. 최종적으로는 Django signal로 도메인 변경 시점에 Kafka로 발행하는 단순한 방식을 택했다.
2. **정합성 검증** — Django Signal 방식으로 작업하더라도 데이터가 누락될 가능성은 충분히 있었다. 그래서 이를 보완하기 위해 레거시에 API relay를 두어, 해당 API가 호출되면 레거시 데이터와 새 시스템의 ES Projection을 비교·검증하고 불일치를 잡아냈다.
3. **기존 데이터 백필** — 실시간 변경분과 별개로, 이미 쌓여 있던 과거 데이터를 옮겨야 했다. 이를 위해 일반 Command와 구분되는 `Migrate*` 커맨드/이벤트를 따로 두었다. 마이그레이션 이벤트는 일반 이벤트와는 다르게, 대량 적재가 필요하기 때문에 불필요한 validation 로직을 제거하고 batch 처리를 통해 빠르게 처리되도록 하여, 일반 이벤트와 구분하였다.

### 시행착오

&nbsp;&nbsp;&nbsp;아무래도 제일 힘들었던 점은 **초반 프로젝트 구조를 잡는 작업**이었다. Django는 초기 프로젝트 셋업이 매우 간단한 편이다. 반면 Spring Boot는 config를 직접 작성해 의존성을 주입해줘야 했고, 이 과정에서 실수가 많이 발생했다(런타임에 설정 오류가 발목을 잡는 케이스가 잦았다). 추가적으로 JPA, Serializer 설정을 하는 데 적잖이 헤맸는데, 자세한 내용은 다음 TroubleShooting 부분에서 다룬다.

&nbsp;&nbsp;&nbsp;그리고 코드가 Zero인 상태로 여럿이 함께 작업하다 보니 코드 일관성이 지켜지지 않았다. 프로젝트 초기에 AI 코드 지침 파일도 만들어 따르도록 강제했지만, 생각보다 버그도 많았고 제대로 따르지 않는 경우가 잦았다. 그래서 [konsist](https://github.com/LemonAppDev/konsist)를 도입해 코드 일관성을 강제했고(의존성 방향, 클래스명, 패턴 강제) 결과는 훨씬 성공적이었다. 어느 정도 코드 구조가 잡힌 이후로는 빠르게 마이그레이션을 진행할 수 있었다.

## TroubleShooting

---

&nbsp;&nbsp;&nbsp;이번엔 프로젝트를 진행하면서 겪은 TroubleShooting 들을 정리해보려 한다. 대부분 Django에서는 겪지 않던, 정적 타입·JVM 생태계로 옮기며 새로 마주친 문제들이었다.

### Aggregate 역직렬화 실패 — Kotlin backing field 접근 문제
&nbsp;&nbsp;&nbsp;이벤트 소싱은 Aggregate를 이벤트 replay로 복원하지만, 이벤트가 쌓일수록 매번 전체를 replay하는 비용이 커진다. 그래서 Axon의 Snapshot 기능을 활용해 Aggregate 상태 전체를 저장해두고, 다음 로드 때는 스냅샷 이후의 이벤트만 replay하도록 하였다. 하지만 테스트 중에 Snapshot 데이터를 제대로 불러오지 못하는 문제가 있었는데, 문제는 바로 이 Snapshot 저장시점에서 발생했다. Jackson이 Aggregate의 상태 필드를 읽어 저장해야 하는데 이를 제대로 읽지 못해 빈값으로 저장되어 버렸다(Mangling). 원인은 **Kotlin의 접근 제어**였다. 상태를 노출하는 getter를 `internal`로 선언해뒀는데(모듈 경계를 지키기위해), Jackson이 이 필드를 프로퍼티로 인식하지 못한 것이었다.
&nbsp;&nbsp;&nbsp;Python에서는 동적 타입이고 별도의 접근제어가 없어 겪을 일이 없던 문제였는데, Kotlin은 정적 타입에 `internal`·`private` 과 같이 접근제어를 지정할수 있기 때문에 해당 이슈가 발생했었다.

### 제각각인 ObjectMapper

&nbsp;&nbsp;&nbsp;개발을 진행하면서 Serializer 관련 에러가 계속 이어졌는데, 직렬화가 일어나는 위치마다 요구사항이 달랐기 때문이다. 정리해보니 매퍼는 용도별로 네 개가 필요했다.

- **웹 응답용**(`objectMapper`, `@Primary`) — API로 나가는 JSON은 타입 정보가 필요 없음.
- **Axon 이벤트·스냅샷용**(`axonObjectMapper`) — 반대로 타입 정보가 꼭 필요. 저장된 이벤트를 다시 읽어 복원할 때 "이게 어떤 구체 타입이었는지"를 알아야 한다.
- **JPA JSON 컬럼용**(`jpaObjectMapper`) — Read Model의 JSON 컬럼에 저장할 때는 다시 순수 JSON이어야 한다.
- **Kafka 메시지 파싱용**(`messagePayloadObjectMapper`) — 레거시에서 들어오는 메시지를 읽는 매퍼. 여기만 `FAIL_ON_UNKNOWN_PROPERTIES` 등을 켜서, 스키마가 어긋나면 조용히 넘기지 않도록 함.

&nbsp;&nbsp;&nbsp;외부(레거시)에서 들어오는 메시지는 엄격하게 검증해 바로 잡아내고, 내부 데이터는 좀 널널하게(`FAIL_ON_UNKNOWN_PROPERTIES` off) 흘려보내는 식이다. 여기저기서 새로 만들어 쓰던 인스턴스를 걷어내고, 위 네 개를 용도별 Bean으로 나눠 관리하는 쪽으로 정리했다. 각 Mapper 설정을 고정해두고, 주입받는 쪽에서는 `@Primary`로 기본(웹) 매퍼를 두고 나머지는 `@Qualifier`로 어떤 매퍼를 쓰는지 명시적으로 드러나게 했다.

### Bulk 처리 30초 — 직렬 I/O 병목과 병렬 dispatch

&nbsp;&nbsp;&nbsp;운영에서 마주친 성능 문제다. 대량 적립 메시지 한 건에 약 1,500개의 거래가 담겨 발행됐는데, 이 메시지 하나를 consume하는 데 길게는 30초가 걸렸다. 원인을 파악해보니 Axon의 `commandGateway.sendAndWait()`은 **블로킹** 호출이었다. 커맨드를 보내고 Aggregate 로드 → 이벤트 저장 → 응답까지 그 스레드가 블록킹 되고있었다.

&nbsp;&nbsp;&nbsp;대부분의 시간이 gRPC 응답을 기다리는 대기 시간이라, 병렬로 처리하면 크게 줄일 수 있는 종류의 문제였다. 다만 아무렇게나 병렬화할 순 없었다. 적립 잔액은 유저별 누적값이라 **같은 유저의 거래는 순서를 지켜야** 정합성이 맞는다. 반면 서로 다른 유저는 완전히 독립적이다. 그래서 원칙을 "그룹 간 병렬 / 그룹 내 순차"로 잡았다 — 유저별로 묶어 그룹끼리는 병렬로, 한 그룹 안에서는 순차로 처리하도록 하였다.

```kotlin
val semaphore = Semaphore(bulkDispatchConcurrency)

val futures = transactions
    .groupBy { it.userId }                   
    .map { (_, userTransactions) ->
        CompletableFuture.runAsync({          // 그룹마다 가상 스레드로 병렬
            semaphore.acquire()               // 동시 진행 중인 작업 수 제한
            try {
                userTransactions.forEach { ... }  
            } finally {
                semaphore.release()
            }
        }, taskExecutor)
    }
CompletableFuture.allOf(*futures.toTypedArray()).join()   // 전부 끝날 때까지 대기
```
&nbsp;&nbsp;&nbsp;코드에 대한 설명을 덧붙이면,

&nbsp;&nbsp;&nbsp;**세마포어로 동시성을 제한한 이유.** 가상 스레드는 1,500개를 만들어도 부담이 없다. 문제는 스레드가 아니라, 그 뒤에 있는 Axon Server나 DB 같은 자원들이었다. 제한 없이 한꺼번에 dispatch하면 이벤트 저장소인 Axon Server로 순간적으로 1,500개의 요청이 몰리고, 그 이벤트를 뒤이어 소비하는 Projection에도 같은 크기의 부하가 한 번에 걸린다. 그래서 세마포어로 상한을 둬 부하를 방지하였다.

&nbsp;&nbsp;&nbsp;**작업 완료 전에 리턴하면 안 된다.** 핸들러가 리턴하는 순간 Kafka offset이 커밋된다. `allOf().join()`으로 모든 워커가 끝날 때까지 기다리지 않으면, 아직 처리 중인 메시지가 "성공"으로 커밋되어 유실될 수 있다.

&nbsp;&nbsp;&nbsp;결과적으로 30초 이상 걸리던 작업을 concurrency 8 기준 약 4초까지 줄일 수 있었다.

### JPA와 Bean 스캔 — 흩어진 설정을 끌어모으기

&nbsp;&nbsp;&nbsp;멀티모듈 + 헥사고날로 경계를 나누면서 마주친 건, **스캔 범위를 어떻게 할지에 대한 판단**이었다. Spring Boot는 기본적으로 `@SpringBootApplication`이 붙은 클래스의 하위 패키지만 자동 스캔하는데, 우리는 의도적으로 도메인, `-api`, 공통 설정을 모듈로 갈라 둔 상태였다. 즉 실행 모듈이 실제로 필요로 하는 빈·엔티티·설정 상당수가 스캔 기본 범위 바깥에 있었다.

- `common` 모듈의 공통 설정(`configs`, `axon`, `kafka`, `db` 등)
- `-api` 모듈에 정의한 JPA 엔티티
- Axon 프레임워크가 관리하는 엔티티(토큰 스토어, DLQ, Saga, 이벤트 스토어)

&nbsp;&nbsp;&nbsp;그래서 `@ComponentScan`과 `@EntityScan`의 대상 패키지를 명시적으로 넓혀줬다.

```kotlin
@SpringBootApplication
@ComponentScan(basePackages = [
    "<도메인>", "axon", "configs", "kafka", "db",       // 공통 모듈의 빈·설정
    "org.axonframework.eventhandling.deadletter.jpa",  // Axon DLQ 빈
])
@EntityScan(basePackages = [
    "com.paywatch.<도메인>.api.outbound.db",             // Read Model 엔티티
    "org.axonframework.eventhandling.tokenstore.jpa",   // 토큰 스토어
    "org.axonframework.eventhandling.deadletter.jpa",   // DLQ
    "org.axonframework.eventsourcing.eventstore.jpa",   // 이벤트 스토어
])
class Application
```

## 마치며

---

&nbsp;&nbsp;&nbsp;이번 프로젝트는 Django 기반 레거시를 DDD와 이벤트 기반 구조로 다시 세우는 작업이었다. 레거시를 분석해서 이벤트를 도출하고 Aggregate로 묶는 과정을 거치며, 흩어져 있던 로직이 도메인 단위로 모였고 모듈 경계도 코드와 빌드 설정에 드러나게 됐다. 이 점은 분명한 소득이었다.

&nbsp;&nbsp;&nbsp;물론 트레이드오프도 존재했다. 이벤트 소싱과 Axon, Kotlin·Spring 생태계 모두 팀에 처음이었던 만큼 러닝커브가 있었고, 직렬화·스캔 설정처럼 Django에서는 신경 쓸 일 없던 부분에서 시행착오를 겪었다. 이벤트 소싱 자체도 만능은 아니어서, Read 모델과의 최종 일관성이나 운영 도구(DLQ 재처리 등)에 대한 고민이 새로 생겼다. 

&nbsp;&nbsp;&nbsp;현재는 레거시 Django와 새 시스템을 함께 운영하면서, **새로 추가되는 기능은 새 시스템 쪽에서 개발**하고 있다. 레거시를 한 번에 걷어내는 대신 새 기능부터 새 구조로 흘려보내며 점진적으로 대체해 가는 방식이다. 또 이벤트로부터 만들어지는 Read Model(Projection)은 조회에 적합한 형태라, 지금은 챗봇이나 대시보드 조회처럼 다른 쪽에서도 활용되고 있다.

&nbsp;&nbsp;&nbsp;아직 마이그레이션이 끝난 단계는 아니지만, 도메인을 코드로 명확히 표현하고 변경을 이벤트로 추적할 수 있게 된 지금의 구조는 앞으로 유지보수나 기능개발에 도움이 될거라 생각한다.