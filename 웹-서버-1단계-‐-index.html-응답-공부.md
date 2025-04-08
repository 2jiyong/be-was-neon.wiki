## 웹 서버 1단계 - index.html 응답
### 구현 내용
Thread 기반을 Concurrent 패키지를 사용하도록 변경.  
Request Line에서 path를 분리하여 정적 파일의 내용을 반환하도록 함.
### 공부 내용
#### 스레드
##### Synchronized
synchronized는 여러 스레드가 동시에 공유 자원에 접근할 때 발생할 수 있는 문제를 막기 위해 사용한다.  
synchronized는 크게 메서드 전체 또는 코드 블록에 사용할 수 있다.  

synchronized는 메서드 자체에 락을 거는 게 아니라, 객체에 락을 거는 것으로, 해당 객체의 synchronized 메서드에 이미 누군가 접근해 있다면, 접근할 수 없게 한다.  
그래서 해당 객체의 다른 synchronized 메서드에도 접근할 수 없다.(해당 객체에 락이 걸려 있으므로)

##### Spring Web MVC에서 스레드
Spring Web MVC는 기본적으로 스레드-기반 요청 처리 모델이다. 
클라이언트 A → 톰캣 → DispatcherServlet → Controller 으로 각 요청마다 스레드가 따로 동작한다.  
모든 작업이 끝날 때까지 그 스레드 점유하기 때문에, 사용자 수 = 스레드 수가 된다.  
이렇게 되면, 스레드가 DB응답을 기다리거나 API를 기다리며 낭비가 되기 때문에 비동기 + 논블로킹 처리 모델로 처리하는게 좋다.  

비동기 + 논블로킹 처리 모델은 스레드는 요청만 받고, 처리는 다른 스레드에게 넘기고 바로 해제되어, 최적화가 좋다.  
비동기 + 논블로킹을 하면 다른 스레드에게 작업을 시키고 다시 요청을 받으러 갈 수 있다.  

##### 비동기 + 블로킹 vs 동기
비동기를 해도 블로킹이면 다음 코드를 실행할 수 없는데, 동기랑 무엇이 다를까? 
개발자 입장에서는 비동기를 해도 블로킹이면 어차피 다음 코드를 실행할 수 없는 것은 같지만, 동기는 해당 작업을 직접 실행하는 것이고, 비동기는 해당 작업을 다른 스레드에 위임하는 것이다.  
즉, 작업 실행의 주체가 다르고, 비동기 + 블로킹은 논블로킹으로 바꾸기 쉽고, 다른 스레드에게 넘긴 작업을 또 여러 스레드에서 병렬로 처리하도록 하여 빠르게 작업을 완료하도록 할수도 있다.  

##### 스레드의 종료
직접 생성한 Thread는 run() 메서드가 끝나는 순간 종료되고, 더 이상 참조하지 않으면 GC(가비지 컬렉션) 대상이 돼서 자동으로 제거된다.  

> Q : 스레드를 실행시켜놓고, 참조를 없애면 GC 대상이 되는거야?   
> A: 스레드가 실행 중이면, JVM 내부에서 "그 스레드를 관리하기 위한 참조"가 이미 존재하고 있기 때문에 GC 대상이 되지 않는다.    
> 스레드의 실행이 끝나고, 참조도 없어져야 GC 대상이 된다.    

##### WAS에서의 스레드 풀 개수
WAS에서 스레드 풀에서 명시적으로 몇개의 스레드를 사용할 것인지를 정할 수 있다.  
>Q : 스레드 풀에서 몇 개의 스레드를 사용하는게 좋을까?  
> A : 작은 규모 WAS에서는 10~50개 사이에서 시작하는 게 안전하고, 서비스 특성 따라 성능 측정 후 점진적 조정이 가장 현명한 방식이야  

>Q : 성능은 어떻게 측정하는데?   
> A : 부하 테스트 툴을 사용하여(외부에서 트래픽 때리기) 결과로 평균 응답시간, 실패율, 처리량 등을 볼 수 있음.  
> "측정 → 분석 → 조정 → 다시 측정" 이걸 반복하면서 가장 효율적인 스레드 풀 크기를 찾아갈 수 있음.  
이 과정을 흔히 성능 프로파일링(performance profiling) 또는 **성능 튜닝(performance tuning)**이라고 부른다.    

#### Socket
##### 자바 소켓
소켓이란?  
네트워크 통신을 위한 양 끝단의 연결 지점으로, 소켓은 네트워크를 통해 데이터를 주고받기 위한 통신의 출입구라고 보면 된다.  
흔히 말하는 "클라이언트-서버 통신"에서, 서로 다른 컴퓨터 간에 데이터를 주고받기 위한 연결점이다.  

##### ServerSocket
서버 쪽에서 사용되는 소켓으로, 클라이언트의 연결 요청을 기다리고(=listen), 요청이 오면 연결을 수락(=accept)하는 역할을 한다.  
그 다음에는 실제 데이터 송수신을 위한 Socket 객체를 만들어 주고, 실제 통신은 그 Socket 객체를 통해 한다.  
```java
ServerSocket server = new ServerSocket(8080); // 8080번 포트에서 대기
Socket client = server.accept(); // 클라이언트가 연결하면 여기서 멈췄다가 연결 수락
```

##### Socket
클라이언트와 서버 양쪽 모두에서 사용되는, 실제로 데이터를 주고받는 통신 도구이다.  
Socket 객체를 통해 입력 스트림(InputStream), **출력 스트림(OutputStream)**을 열어서 데이터를 주고받는다.  

내부적으로는 JVM이 네이티브 라이브러리를 통해 OS의 socket() 시스템 콜을 호출해서 실제 커널 레벨의 소켓 핸들러를 생성함.
자바가 아무리 객체지향이고 고수준이라 해도, 결국 네트워크 통신은 운영체제의 시스템 콜을 통해 이뤄진다.  

Socket은 양방향 연결이기 때문에 클라이언트도 서버에게 메시지를 보내고, 서버도 클라이언트에게 응답할 수 있다.
한 번 연결이 맺어지면, Socket은 그 둘 사이에 통로를 양방향으로 뚫어주는 것이다.  

```java
OutputStream out = socket.getOutputStream();  //  서버로 데이터 보내기
InputStream in = socket.getInputStream();     //  서버로부터 데이터 받기
```
그래서 이렇게 소켓을 통해 서버로 데이터를 보내거나 받을 수 있음.  

>Q : out, in 그리고 스트림이 갑자기 왜 나오는지 이해가 잘 안되네?    
A : 자바에서 Stream은 한 번 생성해 놓고 계속 사용할 수 있는 통로야.    
그래서 미리 꺼내놓고 변수에 저장해두는 것이 훨씬 편해.    
나중에 out.write(...)나 in.read(...) 할 때 socket.get~()을 매번 쓰는 것보다 깔끔하고 효율적이니까.    
소켓 객체가 생성되었다는 것 그 자체가 이미 연결된 것이고, in과 out을 선언한 건 단순히 입출력 통로를 편히 쓰기 위해 선언해 놓은 것!    
서버 입장에서 클라이언트에 내용을 보내고 싶다면 out.write()를 사용하고, 읽을 때는 in으로 읽음(보통 BufferedReader를 써서 한 줄 씩 읽음)    

>Q : TCP에서는 요청-응답뿐만 아니라, 다시 응답을 잘 받았다는 것도 주고받는데 그건 누가해?    
A : 전부 TCP가 네가 모르게 백그라운드에서 알아서 처리해줘    
너는 단지 write() 하고, read()만 하면 됨!    

브라우저(클라이언트)가 먼저 소켓을 만들어서 서버에 연결 요청을 보내고 서버는 ServerSocket으로 그 요청을 받아들이면서, 그에 대응하는 Socket을 새로 생성하는 것.  




>Q : 그럼 socket()은 뭘 만들어주는 건데?    
A : 커널 내부에 네트워크 소켓 구조체를 만들어줘    
연결 상태, 버퍼, 포트, IP, 프로토콜 등 모든 정보가 거기 들어가    
이 소켓은 **파일 디스크립터(fd)**처럼 관리됨 → int 값 하나로 다루는 거야!    



```java
try (ServerSocket listenSocket = new ServerSocket(port)) {
    logger.info("Web Application Server started {} port.", port);

    // 클라이언트 연결 요청이 올 때까지 대기 (accept는 블로킹 메서드)
    Socket connection;
    while ((connection = listenSocket.accept()) != null) { 
        // 연결이 수락되면, 클라이언트와 통신 가능한 Socket 객체가 생성됨
            // 해당 소켓을 처리할 새로운 스레드를 생성하고 RequestHandler에 전달
            // 이 스레드 내부에서 클라이언트와의 입출력 통신을 처리함
        Thread thread = new Thread(new RequestHandler(connection));
        thread.start(); 
    }
}
```

##### read(), write()
```java
// in은 InputStream
BufferedReader br = new BufferedReader(new InputStreamReader(in, "UTF-8"));
```
네트워크에서 클라이언트가 보낸 데이터를 InputStream을 통해 받으면, 그 데이터는 바이트 형태로 오고, InputStreamReader는 그 InputStream을 문자(character) 기반으로 변환해주는 클래스다.  
BufferedReader는 InputStreamReader에서 읽은 문자를 버퍼링하여 한 번에 많은 데이터를 읽을 수 있게 도와주는 클래스다.  
기본적으로 readLine()을 사용하면 한 줄씩 읽게 되어, 줄 단위로 데이터를 처리할 수 있게 된다.  

###### read() 메서드
InputStream의 read() 메서드는 바이트 단위로 데이터를 읽는 메서드다. 
블로킹 방식으로 동작하며, 데이터가 준비될 때까지 기다린다.  
read()는 한 번에 한 바이트씩 읽고, 0 또는 -1을 리턴할 때까지 대기함.  

###### readLine() 메서드
BufferedReader의 readLine() 메서드는 줄 단위로 데이터를 읽는 메서드다.  
블로킹 방식으로 동작하지만, 줄 끝(\r\n)을 만날 때까지 대기한다.  
클라이언트가 보내지 않으면, readLine()은 줄 끝인 \r\n을 만나기 전까지 계속 대기한다.  

클라이언트가 데이터를 보내지 않으면 read()와 readLine()은 모두 블로킹 상태로 대기할 수밖에 없다.  

###### write() 메서드
OutputStream의 write() 메서드는 데이터를 송신하는 데 사용된다.  

블로킹 방식으로 동작하며, 전송할 데이터를 보내기 전까지 기다린다.  
네트워크가 가득 차 있거나 상대방이 데이터를 받지 않으면, write()는 블로킹 상태로 멈출 수 있다.  

상대방이 데이터를 받을 준비가 되지 않으면, write()는 데이터를 보낼 때까지 대기할 수 있다.  

###### DataOutputStream
DataOutputStream은 자바에서 바이너리 데이터를 효율적으로 전송하기 위한 출력 스트림 클래스로 사용된다.  

기본 OutputStream은 바이트 단위로만 데이터를 전송하기 때문에, 문자, 정수, 부동소수점 숫자 등을 다루는 데 불편할 수 있다.  
DataOutputStream은 데이터를 일반적인 바이트 형식으로 변환한 뒤, 그 데이터를 순차적으로 보내도록 도와준다.  

```java
DataOutputStream dos = new DataOutputStream(out);
```
이렇게 OutputStream을 감싸서 사용하는데, write를 하고 싶으면, dos의 write 메서드들을 사용하면 된다.  

write(byte[] v): 바이트 배열을 전송  
writeInt(int v): int 값을 4바이트로 전송  
writeUTF(String str): UTF-8 문자열을 전송  
writeDouble(double v): double 값을 8바이트로 전송  
writeChar(int v): 단일 char 값을 전송  

기존 OutputStream의 write() 메서드는 바이트 단위로 데이터를 전송하기 때문에, 구체적인 데이터 형식을 처리할 수 없고, 대신 데이터를 직접 바이트 배열로 변환해서 전송해야 함.  
반면, DataOutputStream은 정수, 문자열, 실수 등을 자동으로 변환하여 올바른 형식으로 네트워크나 파일로 전송해준다.  

DataOutputStream은 버퍼링되기 때문에, write가 전부 끝났으면 항상 flush()메서드로 버퍼를 강제로 전송해야한다.  

#### 정적 파일 전달
```java
Path filePath = Paths.get("./src/main/resources/static" + url);
byte[] body = Files.readAllBytes(filePath);
```
기존에는 이렇게 사용했는데, 이 자바 코드를 빌드한 jar 파일 안에 포함된 리소스는 실제 파일 시스템에 존재하는 것이 아니라, .jar 파일 안에 있는 데이터이기 때문에 Paths.get()과 같은 방식으로는 접근할 수 없다.  
 
따라서 .jar 파일 내에 포함된 리소스를 읽을 때는 파일 시스템 접근 대신 **Class.getResourceAsStream()**을 사용해야 한다.  
```java
InputStream inputStream = getClass().getResourceAsStream("/static" + url);  
byte[] body = inputStream.readAllBytes();
```
이렇게 하면 클래스패스에 포함된 리소스 파일을 읽을 수 있다.   
**getClass()**는 현재 인스턴스가 속한 클래스를 참조하는 메서드다.  
**getClass().getResourceAsStream()**은 현재 클래스의 경로를 기준으로 리소스를 찾는다.  
만약 경로가 /로 시작하면 절대경로를 뜻하고, 이는 클래스패스의 루트를 말한다.   
메서드는 어쨌든 Class의 인스턴스를 통해 호출해야 하기 때문에 절대 경로를 사용하더라도 getClass()가 필요하다.
경로가 /static으로 시작하므로, 클래스패스의 루트에서 static 폴더를 찾는 방식이다.

.jar 파일의 구조는 이런식으로 되어 있고, 루트에 static이 있다.  
```
MyApp.jar
├── META-INF/
│   └── MANIFEST.MF
├── com/
│   └── ... (컴파일된 클래스 파일들)
├── static/
│   └── ... (정적 리소스들, 예: CSS, JS, 이미지 등)
└── templates/
└── ... (템플릿 파일들, 예: HTML, Thymeleaf 템플릿 등)
```
>Q : .jar파일의 내부에서 리소스를 가져오는 것이라면, 로컬에서 할 때는 왜 빌드하지 않고도 실행이 가능하지?    
> A : IDE에서 실행하면, 내부적으로는 “.jar처럼” 컴파일된 결과(.class)와 리소스들이 클래스패스에 포함된 상태로 실행되기 때문이다.  

> Q : 인풋스트림을 사용하는 이유는 ?    
A : 전체 파일을 한 번에 읽어오는 방식 (readAllBytes())도 있지만, 큰 파일을 메모리로 한 번에 읽는 것은 비효율적일 수 있다.    
대신 스트림을 사용하면 파일을 한 번에 작은 부분씩 읽고 필요한 데이터만 점진적으로 메모리에 로드할 수 있다.    

#### Accept, Content-Type 헤더
###### Accept 헤더
클라이언트가 서버에 보내는 HTTP 요청 헤더 중 하나로, 클라이언트가 **어떤 미디어 타입(콘텐츠 유형)**의 응답을 받아들일 수 있는지를 서버에 알립니다.  
예시:
`Accept: text/html, application/xhtml+xml, application/xml;q=0.9, */*;q=0.8`
q 파라미터(품질 값)를 통해 선호도를 표현할 수 있습니다.  

서버는 클라이언트가 요청한 자원의 응답을 생성할 때, Accept 헤더에 명시된 미디어 타입 중 하나로 응답을 제공하려고 합니다.  
##### Content-Type 헤더
HTTP 요청이나 응답의 **본문(body)**에 담긴 데이터의 미디어 타입을 명시합니다.  
예시:  
`Content-Type: text/html; charset=UTF-8`  
서버가 클라이언트에게 HTML 문서를 보낼 때, 문서의 인코딩 방식까지 함께 명시합니다.  

Accept:  
클라이언트가 어떤 형식의 응답을 받을 수 있는지에 대한 정보를 서버에 전달합니다.  

Content-Type:  
실제로 전송되는 데이터의 형식을 정의합니다.  
요청 본문이나 응답 본문이 어떤 미디어 타입으로 인코딩되어 있는지 명시합니다.  
클라이언트가 서버에 보낼 때, 서버가 클라이언트에게 보낼 때 모두 사용합니다.  

