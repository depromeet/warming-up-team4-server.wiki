## Protocol Buffers

gRPC는 JSON과 같은 데이터 타입을 사용 할 수 있지만 보통 구글의 오픈소스 직렬화 프로토콜인 프로토콜버퍼(Protocol buffer)를 이용한다.

개발자는 proto 파일에 직렬화하려는 데이터의 구조를 정의하면 된다. 

이 파일의 확장자는 .proto이다. 

이 파일에는 Key, Value로 구성된 필드를 포함하는 논리적 레코드 정보를 가지고 있다.

이렇게 만들어진 proto 파일은 프로토콜버퍼 컴파일리언 protoc를 이용해서 원하는 언어의 데이터 엑세스 클래스 코드로 만든다. 

선택한 언어가 C++이었다면, 컴파일러는 Person 이라는 클래스를 만들 것이다. 

그 다음 응용 프로그램에서는 이 클래스를 이용하여, Person 프로토콜버퍼 메시지를 채우고 직렬화 할 수 있다.

### [예시](https://github.com/depromeet/warming-up-team4-proto)

**우리의 경우 Frontend는 Swift를, Backend는 Java를 사용했다.**

출처: https://www.joinc.co.kr/w/man/12/grpc