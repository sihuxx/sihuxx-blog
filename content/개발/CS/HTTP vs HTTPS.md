![HTTP와 HTTPS 비교|599](https://www.cloudflare.com/img/learning/security/glossary/what-is-ssl/http-vs-https.svg)
## 1. HTTP

> Hyper Text Transfer Protocol

- 서버, 클라이언트 모델을 따라 데이터를 주고받기 위한 프로토콜
- 클라이언트(웹 브라우저)와 서버(웹 서버) 간 요청/응답 구조로 작동, 80번 포트 사용
- Method, Path, Version, Headers, Body 등으로 구성된다.![[Pasted image 20261206165650.png]]
- 암호화가 되지 않은 평문 데이터를 전송하는 프로토콜
	- HTTP로 비밀번호나 주민등록번호 등을 주고받으면 제 3자가 정보 조회 가능
	- 이러한 문제를 해결하기 위해 HTTPS 등장

## 2. HTTPS

> Hyper Text Transfer Protocol Secure

- HTTP에 암호화가 추가된 프로토콜
- HTTP에 SSL/TSL 프로토콜을 추가하여 보안 측면을 강화한 프로토콜
- 네트워크 상에서 중간에 제3자가 정보를 볼 수 없도록 암호화를 지원하고, 443번 포트를 사용한다.

**SSL** (Secure Socket Layer) / **TLS** (Transport Layer Security)
- SSL은 넷스케이프에서 개발한 암호화 프로토콜로, 몇 가지 취약점을 보완해 TLS를 개발했다. 
- 현재 HTTPS에서 통용되는 방식은 TLS지만, SSL이라는 명칭이 사라지지 않아 SSL/TLS라고 부른다.

## 3. 암호화 방식![[Pasted image 20261206171642.png]]

**대칭키 암호화**
- 클라이언트와 서버가 동일한 키를 사용해 암호화/복호화 진행
- 키가 노출되면 매우 위험하나 연산 속도가 빠름

**비대칭키 암호화**
- 1개의 쌍으로 구성된 공개키와 개인키를 암호화/복호화 하는데 사용함
- 키가 노출되어도 비교적 안전하지만 연산 속도 느림

## 4. HTTPS 작동 원리

![[Pasted image 20261206171720.png]]

**핸드셰이크 과정**
* 클라이언트가 무작위 데이터를 서버로 전송
* 서버가 인증서(공개키 포함)와 무작위 데이터를 클라이언트로 반환
* 클라이언트가 인증서를 검증하고, 대칭키 재료를 서버 공개키로 암호화해서 전송
* 서버가 개인키로 복호화해서 같은 재료를 획득
* 양쪽이 같은 대칭키를 생성
* 이후 모든 통신은 대칭키로 암호화

**역할 정리**
* 비대칭키: 대칭키를 안전하게 전달하는 용도
* 대칭키: 실제 데이터 통신 용도

## 5. HTTP 메소드
| 메서드 | 역할 |
|---|---|
| GET | 리소스 조회 |
| POST | 리소스 생성, 데이터 처리 |
| PUT | 리소스 전체 교체 |
| PATCH | 리소스 일부 수정 |
| DELETE | 리소스 삭제 |
| HEAD | 헤더 정보만 조회 |
| QUERY | 바디에 조건을 담아 안전하게 조회 |


참고 자료
- [HTTP vs HTTPS 가볍게 살펴보고, 대답해보기! - 개발자 May](https://devlog-may.tistory.com/entry/HTTP-vs-HTTPS-%EA%B0%80%EB%B3%8D%EA%B2%8C-%EC%82%B4%ED%8E%B4%EB%B3%B4%EA%B3%A0-%EB%8C%80%EB%8B%B5%ED%95%B4%EB%B3%B4%EA%B8%B0)
- [HTTP와 HTTPS의 개념 및 차이점 - 망나니 개발자](https://mangkyu.tistory.com/98)
- [HTTP VS HTTPS - 박감자](https://velog.io/@chay140/HTTP-VS-HTTPS)  