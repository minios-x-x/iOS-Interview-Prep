# 처음부터 끝까지, 요청 하나를 직접 재 보기 (5/5)

[1편](https://velog.io/@jxxnnee/iOS-URLSession-요청은-어떻게-서버까지-갈까)은 이 코드에서 시작했다.

```swift
let (data, response) = try await URLSession.shared.data(
    from: URL(string: "https://api.example.com/users")!
)
```

그동안 이 한 줄 아래에서 일어나는 일을 나눠서 봤다. 마지막 편에서는 흩어진 내용을 한 줄로 잇고, 단계마다 걸리는 시간을 **직접 재 본다.** 그리고 처음에 답하지 못했던 질문으로 돌아간다.

> `URLSession`으로 API를 호출할 때, OSI 7계층 중 어떤 계층이 관여할까?

## 1. 처음부터 끝까지

Wi-Fi에 막 접속한 아이폰이 처음 가는 서버에 요청을 보낸다고 하자(HTTP/1.1과 HTTP/2 기준).

| 순서 | 하는 일 | 나온 편 |
|---|---|---|
| 1. DHCP | 내 IP, 서브넷 마스크, 게이트웨이, DNS 서버 주소를 받는다 | 3 |
| 2. ARP | 밖으로 보낼 때 맡길 게이트웨이의 MAC 주소를 알아낸다 | 3 |
| 3. DNS | 서버 이름을 IP 주소로 바꾼다 | 1 |
| 4. TCP | 3-way handshake로 연결을 맺는다 | 1 |
| 5. TLS | 상대를 확인하고 암호화에 쓸 키를 만든다 | 2 |
| 6. HTTP | 요청을 보내고 응답을 받는다 | 1 |

각 단계는 앞 단계의 결과를 쓴다. DNS 서버의 주소를 알아야 이름을 물어볼 수 있고, 서버의 IP를 알아야 연결할 수 있고, 연결이 있어야 그 위에서 암호화를 준비할 수 있다.

1번은 보통 앱이 요청하기 전에 끝나 있고, 2번은 알아낸 값을 잠시 저장해 두고 쓴다. 앱이 요청할 때마다 신경 쓸 것은 3번부터다.

## 2. 직접 재 보기

### 2-1. URLSessionTaskMetrics

`URLSessionTaskMetrics`는 요청 하나의 단계별 시작과 끝 시각을 알려 준다. 델리게이트 메서드로 받는다.

```swift
final class MetricsLogger: NSObject, URLSessionTaskDelegate {
    func urlSession(_ session: URLSession, task: URLSessionTask,
                    didFinishCollecting metrics: URLSessionTaskMetrics) {
        for t in metrics.transactionMetrics {
            print("프로토콜:", t.networkProtocolName ?? "-", "/ 연결 재사용:", t.isReusedConnection)
            print("DNS :", ms(t.domainLookupStartDate, t.domainLookupEndDate))
            print("TCP :", ms(t.connectStartDate, t.secureConnectionStartDate ?? t.connectEndDate))
            print("TLS :", ms(t.secureConnectionStartDate, t.secureConnectionEndDate))
            print("HTTP:", ms(t.requestStartDate, t.responseStartDate))
        }
        print("전체:", Int(metrics.taskInterval.duration * 1000), "ms")
    }

    private func ms(_ start: Date?, _ end: Date?) -> String {
        guard let start, let end else { return "없음" }
        return "\(Int(end.timeIntervalSince(start) * 1000))ms"
    }
}
```

두 가지를 주의한다.

- **`connectEndDate`는 TLS까지 끝난 시각이다.** Apple 문서에 따르면 이 값은 보안 handshake의 완료까지 포함한다. 그래서 TCP만 보려면 `connectStartDate`부터 `secureConnectionStartDate`까지를 잰다.
- **값이 `nil`일 수 있다.** 기존 연결을 다시 쓰거나 로컬에 있는 응답을 쓰면 DNS, 연결, TLS의 시각이 없다. 측정에 실패한 것이 아니라 그 단계를 **거치지 않은** 것이다.

`transactionMetrics`가 배열인 이유는 리다이렉트처럼 작업 하나에서 요청과 응답이 여러 번 오갈 수 있기 때문이다.

같은 세션으로 같은 주소에 두 번 요청한다. 캐시된 응답을 쓰지 않도록 설정했다.

```swift
let configuration = URLSessionConfiguration.ephemeral
configuration.requestCachePolicy = .reloadIgnoringLocalCacheData
let session = URLSession(configuration: configuration)
let logger = MetricsLogger()
let url = URL(string: "https://httpbin.org/get")!

for _ in 1...2 {
    _ = try await session.data(for: URLRequest(url: url), delegate: logger)
}
```

### 2-2. 결과

Mac(macOS 15.7)에서 실행한 결과다. 네트워크와 시점에 따라 값은 달라진다.

| 단계 | 첫 번째 요청 | 두 번째 요청 |
|---|---|---|
| DNS | 6ms | 없음 |
| TCP | 235ms | 없음 |
| TLS | 225ms | 없음 |
| HTTP (요청 시작부터 응답의 첫 바이트까지) | 198ms | 193ms |
| **전체** | **679ms** | **196ms** |

두 번째 요청은 DNS, TCP, TLS가 통째로 사라졌다. 1편에서 본 **Keep-Alive**다. 연결은 세션에 묶여 있으므로, 요청마다 세션을 새로 만들면 매번 첫 번째 요청의 시간을 쓰게 된다.

### 2-3. 왜 셋 다 200ms쯤일까

TCP, TLS, HTTP는 하는 일이 전혀 다른데 걸린 시간은 비슷하다. **셋 다 한 번 보내고 한 번 기다리기 때문**이다.

| 단계 | 보내는 것 | 기다리는 것 |
|---|---|---|
| TCP | `SYN` | `SYN-ACK` |
| TLS 1.3 | 키 교환 재료 | 서버의 재료, 인증서, 서명 |
| HTTP | 요청 | 응답 |

이 서버까지 한 번 왕복하는 시간(RTT)이 200ms 안팎이라고 보면 숫자가 설명된다. 작은 요청에서는 무엇을 계산하느냐보다 **몇 번 왕복하느냐**가 시간을 정한다.

`https://api.github.com/zen`에서는 HTTP 단계가 8ms였다. 같은 코드라도 왕복이 짧은 서버에서는 훨씬 빨리 끝난다. 다만 이 서버의 TCP 단계는 50ms로 HTTP보다 길었는데, 이유는 확인하지 못했다. 모든 단계가 늘 똑같이 나오는 것은 아니다.

그래서 앱을 빠르게 하는 방향도 두 가지로 정리된다.

- **왕복 횟수를 줄인다**: 세션을 재사용해 연결을 다시 쓴다.
- **왕복 거리를 줄인다**: 사용자와 가까운 서버나 CDN을 쓴다.

### 2-4. TCP가 없는 요청

같은 코드로 `https://example.com/`을 재 보니 프로토콜이 `h3`로 나왔다. **HTTP/3**다.

| | HTTP/2 (httpbin.org) | HTTP/3 (example.com) |
|---|---|---|
| "TCP"로 계산한 구간 | 235ms | 1ms |
| TLS 구간 | 225ms | 64ms |

TCP가 빨라진 것이 아니라 **TCP를 쓰지 않은 것**이다. HTTP/3는 UDP 위에서 동작하는 **QUIC**을 쓰고, QUIC은 연결을 맺는 과정에 TLS 1.3의 handshake를 **합쳐서** 진행한다. TCP와 TLS 1.3을 차례로 하면 요청을 보내기 전에 보통 두 번 왕복하는데, QUIC은 보통 한 번이면 된다. 이전에 연결한 적이 있는 서버라면 왕복을 기다리지 않고 데이터를 보내는 0-RTT라는 선택지도 있다. 다만 이 데이터는 누군가 복사해 다시 보낼 수 있어서(재전송 공격), 결제처럼 두 번 처리되면 안 되는 요청에는 맞지 않는다.

서로 다른 서버라서 이 표로 어느 쪽이 빠른지 비교할 수는 없다. 볼 것은 단계의 **모양**이 다르다는 점이다. "DNS → TCP → TLS → HTTP"는 HTTP/2까지의 순서다.

## 3. 처음 질문에 답하기

> `URLSession`으로 API를 호출할 때, OSI 7계층 중 어떤 계층이 관여할까?

**모든 계층이 관여한다.** 다만 관여하는 것과 `URLSession`이 직접 다루는 것은 다르다.

| 계층 | 이 호출에서 하는 일 | 주로 맡는 곳 |
|---|---|---|
| 7 응용 | HTTP 요청과 응답, DNS 조회 | `URLSession`과 시스템 |
| 5~6 | TLS, 데이터 형식 | `URLSession`과 시스템 (JSON 변환은 내 코드) |
| 4 전송 | TCP 연결, 재전송, 포트 | 운영체제 |
| 3 네트워크 | IP 주소로 길 찾기 | 운영체제와 라우터 |
| 1~2 | Wi-Fi나 셀룰러로 신호 보내기 | 하드웨어와 드라이버 |

택배와 비슷하다. 나는 앱에서 발송 버튼만 누르고 트럭과 도로는 다루지 않는다. 그래도 "택배가 도착하는 데 무엇이 필요한가"라고 물으면 트럭과 도로도 답에 들어간다.

이어서 나올 만한 질문에도 짧게 답해 본다.

**HTTP 요청은 어떻게 만들어지나?**
URL, 메서드, 헤더, 본문을 `URLRequest`에 담는다. `Host` 같은 헤더는 시스템이 채우지만, JSON 인코딩과 `Content-Type`, 상태 코드 확인은 내 몫이다. 404나 500은 에러로 던져지지 않는다. (1편)

**TCP 연결과 Keep-Alive는?**
3-way handshake로 연결을 맺고, 응답을 받은 뒤에도 닫지 않고 다음 요청에 다시 쓴다. 이번 측정에서는 679ms가 196ms로 줄었다. (1편, 이 글)

**IP 주소는 어떻게 정해지나?**
내 주소는 Wi-Fi에서는 DHCP로, 셀룰러에서는 통신사에게 받는다. 서버의 주소는 DNS로 알아낸다. IPv6 전용 네트워크에서도 도메인을 쓰면 DNS64와 NAT64를 거쳐 IPv4 서버에 닿을 수 있다. (3편)

**Wi-Fi에서 셀룰러로 바뀌면?**
내 IP가 달라져서 기존 TCP 연결을 이어 쓸 수 없고 다시 연결해야 한다. 진행 중이던 요청을 서버가 처리했는지는 알 수 없으므로, 결제 같은 요청은 중복을 거를 수 있어야 한다. (3편)

## 정리

- 요청은 DNS → TCP → TLS → HTTP로 진행되고, 그 전에 DHCP와 ARP가 길을 준비한다.
- `URLSessionTaskMetrics`로 단계별 시간을 잴 수 있다. `connectEndDate`에는 TLS가 포함되고, 재사용한 연결에서는 값이 `nil`이다.
- 작은 요청의 시간은 대부분 왕복에서 나온다. 연결을 재사용하면 왕복이 줄어든다.
- HTTP/3는 TCP 대신 QUIC을 써서 연결과 TLS를 한 번에 준비한다.
- 모든 계층이 관여하지만, `URLSession`이 직접 다루는 것은 위쪽이다.

## 시리즈를 마치며

| 편 | 질문 |
|---|---|
| [1](https://velog.io/@jxxnnee/iOS-URLSession-요청은-어떻게-서버까지-갈까) | 요청은 어떻게 서버까지 갈까 |
| [2](https://velog.io/@jxxnnee/iOS-HTTPS는-무엇을-어떻게-지켜-줄까) | HTTPS는 무엇을 어떻게 지켜 줄까 |
| [3](https://velog.io/@jxxnnee/iOS-IPv6-전용-네트워크에서도-내-앱은-동작할까) | IPv6 전용 네트워크에서도 내 앱은 동작할까 |
| [4](https://velog.io/@jxxnnee/iOS-Wi-Fi에서만-업로드가-실패한다면-계층으로-원인-좁히기) | Wi-Fi에서만 업로드가 실패한다면 |
| 5 | 그 과정에 시간은 얼마나 걸릴까 (이 글) |

1편을 시작할 때는 "이 한 줄을 실행하면 무슨 일이 일어나나"라는 질문에 대답이 막혔다. 이제는 순서대로 설명할 수 있고, 느리거나 실패할 때 어느 단계부터 볼지도 정할 수 있다.

## 참고

- [URLSessionTaskMetrics](https://developer.apple.com/documentation/foundation/urlsessiontaskmetrics)
- [URLSessionTaskTransactionMetrics](https://developer.apple.com/documentation/foundation/urlsessiontasktransactionmetrics)
- [RFC 9000: QUIC](https://www.rfc-editor.org/rfc/rfc9000)
- [RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001)
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
