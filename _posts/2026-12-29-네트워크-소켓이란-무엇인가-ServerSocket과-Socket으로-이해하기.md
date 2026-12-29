---
layout: post
title: "소켓이란 무엇인가 - ServerSocket과 Socket으로 이해하기"
date: 2026-12-29 23:40:00 +0900
categories: ["네트워크"]
tags: ["network", "socket", "tcp", "java", "serversocket", "was"]
---

Java로 웹 서버를 직접 만들다 보면 가장 먼저 만나는 코드가 있다.

```java
try (ServerSocket listenSocket = new ServerSocket(8080)) {
    Socket connection;
    while ((connection = listenSocket.accept()) != null) {
        executor.execute(new RequestHandler(connection));
    }
}
```

이번 글에서는 **소켓이 무엇이고 누가 만드는지**, `ServerSocket`과 `Socket`이 어떻게 다른지를 작은 예제를 실행해 가며 정리한다.

---

## 1. 소켓은 연결의 끝점이다

네트워크 통신은 프로그램이 직접 하지 않는다. 데이터를 패킷으로 나누고, 순서를 맞추고, 유실되면 다시 보내는 일은 운영체제(OS)의 TCP 구현이 한다. 프로그램은 그 세부를 모르는 채로 "이 상대에게 바이트를 보내고 받는다"만 하면 된다.

**소켓(socket)** 은 그때 프로그램이 쓰는 창구다. 파일을 열면 읽고 쓸 수 있는 핸들을 받듯이, 네트워크 연결을 열면 받는 핸들이 소켓이다.

Java에서 소켓은 스트림 두 개로 보인다.

```java
InputStream in = socket.getInputStream();     // 상대가 보낸 바이트를 읽는다
OutputStream out = socket.getOutputStream();  // 상대에게 바이트를 보낸다
```

브라우저가 보낸 `GET /index.html HTTP/1.1`은 서버 쪽 소켓의 `in`에서 읽히고, 서버가 `out`에 쓴 응답은 브라우저로 간다. HTTP는 이 스트림 위에서 주고받는 텍스트 형식의 약속일 뿐이다.

중요한 점은 **연결 하나에 소켓이 두 개**라는 것이다. 클라이언트와 서버가 각자 자기 쪽 끝점을 하나씩 가진다.

```
[클라이언트 프로세스]                      [서버 프로세스]
   클라이언트의 소켓  ◀════ TCP 연결 ════▶  서버의 소켓
```

한쪽 소켓에 쓴 바이트가 반대쪽 소켓에서 읽힌다. 소켓 자체가 네트워크를 건너가는 일은 없다. 건너가는 것은 바이트뿐이다.

---

## 2. 예제: 에코 서버와 클라이언트

직접 확인하기 위해 받은 한 줄을 그대로 돌려주는 서버를 만든다. 연결이 수립될 때마다 소켓의 양쪽 주소를 출력한다.

```java
public class EchoServer {
    public static void main(String[] args) throws IOException {
        try (ServerSocket listenSocket = new ServerSocket(9090)) {
            System.out.println("listen   : " + listenSocket.getLocalSocketAddress());
            while (true) {
                try (Socket connection = listenSocket.accept()) {
                    System.out.println("accepted : local=" + connection.getLocalSocketAddress()
                            + ", remote=" + connection.getRemoteSocketAddress());
                    BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
                    PrintWriter out = new PrintWriter(connection.getOutputStream(), true);
                    String line = in.readLine();
                    out.println("echo: " + line);
                }
            }
        }
    }
}
```

클라이언트는 접속해서 `hello`를 보내고 응답을 출력한다.

```java
public class EchoClient {
    public static void main(String[] args) throws IOException {
        try (Socket socket = new Socket("localhost", 9090)) {
            System.out.println("connected: local=" + socket.getLocalSocketAddress()
                    + ", remote=" + socket.getRemoteSocketAddress());
            PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
            BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
            out.println("hello");
            System.out.println(in.readLine());
        }
    }
}
```

서버를 띄운 뒤 클라이언트를 두 번 실행한 결과다.

```
# 클라이언트 1
connected: local=/127.0.0.1:57208, remote=localhost/127.0.0.1:9090
echo: hello

# 클라이언트 2
connected: local=/127.0.0.1:57209, remote=localhost/127.0.0.1:9090
echo: hello
```

```
# 서버
listen   : 0.0.0.0/0.0.0.0:9090
accepted : local=/127.0.0.1:9090, remote=/127.0.0.1:57208
accepted : local=/127.0.0.1:9090, remote=/127.0.0.1:57209
```

이 출력에 소켓의 핵심이 거의 다 들어 있다. 하나씩 살펴보자.

---

## 3. 연결은 네 가지 값으로 구분된다

클라이언트 1의 `local`은 `127.0.0.1:57208`이고, 서버가 본 `remote`도 `127.0.0.1:57208`이다. 같은 연결을 양쪽에서 본 것이다.

TCP 연결 하나는 다음 네 값의 조합으로 식별된다.

```
(클라이언트 IP, 클라이언트 포트, 서버 IP, 서버 포트)
```

- **IP 주소**는 어느 컴퓨터인지를 가리킨다.
- **포트**는 그 컴퓨터 안의 어느 프로그램인지를 가리킨다.

두 연결을 나란히 놓으면 이렇다.

| 연결 | 클라이언트 IP | 클라이언트 포트 | 서버 IP | 서버 포트 |
| --- | --- | --- | --- | --- |
| 1 | 127.0.0.1 | **57208** | 127.0.0.1 | 9090 |
| 2 | 127.0.0.1 | **57209** | 127.0.0.1 | 9090 |

서버 포트는 9090 하나뿐인데도 여러 클라이언트가 동시에 접속할 수 있는 이유가 여기 있다. 클라이언트 쪽 포트가 연결마다 다르기 때문에 네 값의 조합이 서로 달라진다. OS는 도착한 패킷의 네 값을 보고 어느 연결(어느 소켓)에 속한 데이터인지 가려낸다.

클라이언트 포트 57208, 57209는 코드에서 지정한 적이 없다. `new Socket("localhost", 9090)`을 호출하면 OS가 비어 있는 포트를 골라 배정한다. 이런 포트를 **임시 포트(ephemeral port)** 라고 한다.

---

## 4. ServerSocket과 Socket은 역할이 다르다

서버 코드에는 소켓이 두 종류 나온다.

| | `ServerSocket` | `Socket` |
| --- | --- | --- |
| 개수 | 서버에 하나 | 연결마다 하나 |
| 역할 | 연결 요청을 받는다 | 상대와 데이터를 주고받는다 |
| 스트림 | 없다 | `getInputStream()`, `getOutputStream()` |
| 상대 주소 | 없다 | 있다 (`getRemoteSocketAddress()`) |

`ServerSocket`은 **듣기 전용**이다. 출력에서 `listen : 0.0.0.0:9090`이라고 나왔듯이 자기 포트만 있고 상대가 없다. 이것으로는 데이터를 읽거나 쓸 수 없다.

`accept()`가 돌려주는 `Socket`은 **특정 클라이언트 하나와 연결된 소켓**이다. `remote`가 채워져 있고, 실제 대화는 여기서 한다.

전화에 비유하면 `ServerSocket`은 대표 번호이고, `Socket`은 연결된 통화 한 건이다. 대표 번호는 하나지만 통화는 걸려 올 때마다 새로 생긴다.

참고로 `new ServerSocket(9090)`은 이미 다른 프로세스가 9090 포트를 쓰고 있으면 실패한다.

```
Exception in thread "main" java.net.BindException: Address already in use
```

같은 주소와 포트로 듣는 소켓은 기본적으로 하나만 있을 수 있기 때문이다.

---

## 5. accept()가 돌려주는 소켓은 누가 만드는가

`accept()`가 돌려주는 `Socket`은 클라이언트가 보내 준 것이 아니다. **서버 쪽 OS와 JVM이 만든다.**

클라이언트가 접속할 때 일어나는 일은 다음과 같다.

1. 클라이언트가 서버의 9090 포트로 연결을 요청한다.
2. 서버 쪽 OS가 클라이언트 쪽 OS와 TCP 연결 수립 절차(3-way handshake)를 마친다.
3. OS는 수립된 연결을 듣기 소켓에 딸린 **대기열(backlog)** 에 넣어 둔다.
4. `accept()`가 대기열에서 연결 하나를 꺼낸다. 대기열이 비어 있으면 연결이 들어올 때까지 **스레드가 멈춰서 기다린다.**
5. OS가 그 연결을 가리키는 파일 디스크립터를 내주고, JVM이 이를 감싼 `Socket` 객체를 새로 만들어 반환한다.

2번과 3번은 Java 코드와 무관하게 OS가 한다. 즉 **연결은 `accept()`를 호출하기 전에 이미 맺어질 수 있다.** 직접 확인해 보자.

```java
public class BacklogDemo {
    public static void main(String[] args) throws Exception {
        try (ServerSocket listenSocket = new ServerSocket(9091)) {
            // accept()를 호출하지 않은 상태에서 클라이언트가 접속한다.
            try (Socket client = new Socket("localhost", 9091)) {
                System.out.println("client connected: " + client.isConnected());
                client.getOutputStream().write("hello\n".getBytes());
                System.out.println("client wrote 6 bytes");

                Thread.sleep(1000);
                try (Socket connection = listenSocket.accept()) {
                    System.out.println("accept returned, available bytes: "
                            + connection.getInputStream().available());
                }
            }
        }
    }
}
```

```
client connected: true
client wrote 6 bytes
accept returned, available bytes: 6
```

서버가 `accept()`를 부르기 전인데도 클라이언트는 연결에 성공했고 데이터까지 보냈다. 1초 뒤 `accept()`가 반환한 소켓에는 그 6바이트가 이미 도착해 있다. 연결을 맺고 데이터를 받아 둔 것은 OS이고, `accept()`는 그 연결을 프로그램에서 쓸 수 있는 객체로 꺼내 온 것뿐이다.

그래서 `Socket` 객체는 연결 그 자체라기보다 **OS 안에 있는 연결을 조작하는 손잡이**에 가깝다.

| 호출 | OS에게 요청하는 일 |
| --- | --- |
| `getInputStream().read()` | 이 연결로 도착한 바이트를 달라 |
| `getOutputStream().write()` | 이 연결로 이 바이트를 보내 달라 |
| `close()` | 이 연결을 끊고 자원을 정리해 달라 |

대기열의 길이에는 한도가 있다. `new ServerSocket(port)`는 기본값으로 50을 요청하며, `new ServerSocket(port, backlog)`로 바꿀 수 있다. 실제 한도는 OS 설정에 따라 달라진다. 서버가 `accept()`를 제때 호출하지 못해 대기열이 가득 차면 새 연결 요청은 거부되거나 무시된다.

---

## 6. 소켓은 반드시 닫아야 한다

소켓 하나는 OS의 파일 디스크립터를 하나 차지한다. 프로세스가 열 수 있는 파일 디스크립터 수에는 한도가 있다(`ulimit -n`으로 확인할 수 있다).

응답을 보낸 뒤 소켓을 닫지 않으면 연결이 쌓이다가 한도에 걸리고, 그 뒤로는 `accept()`가 `Too many open files` 오류로 실패해 새 연결을 받지 못한다.

`Socket`과 `ServerSocket`은 둘 다 `Closeable`이므로 try-with-resources로 여는 것이 가장 안전하다. 예제의 `EchoServer`도 `try (Socket connection = listenSocket.accept())`로 연결마다 소켓을 닫는다.

요청 처리를 다른 스레드에 넘기는 구조라면 주의할 점이 있다. `execute()`는 작업이 끝나기를 기다리지 않고 바로 돌아오므로, `accept()`를 호출한 메인 스레드가 소켓을 닫으면 처리가 시작되기도 전에 연결이 끊긴다. 그래서 이 경우에는 소켓을 넘겨받은 쪽이 처리를 마친 뒤 닫는다. 글 처음의 코드에서는 `RequestHandler`가 그 역할을 맡는다.

---

## 7. 정리

소켓은 프로그램이 네트워크 연결을 읽고 쓰기 위해 쓰는 끝점이다. 연결 하나에는 클라이언트 쪽과 서버 쪽에 소켓이 하나씩 있고, 네트워크를 건너가는 것은 소켓이 아니라 바이트다. 연결은 (클라이언트 IP, 클라이언트 포트, 서버 IP, 서버 포트) 네 값으로 구분되므로 서버 포트가 하나여도 여러 연결을 동시에 가질 수 있다.

`ServerSocket`은 연결 요청을 받기만 하는 소켓이고, `accept()`가 돌려주는 `Socket`이 특정 클라이언트와 데이터를 주고받는 소켓이다. 이 `Socket`은 클라이언트가 보내 주는 것이 아니다. OS가 연결을 맺어 대기열에 넣어 두면 `accept()`가 하나를 꺼내고, JVM이 그것을 `Socket` 객체로 감싸 돌려준다. 소켓은 파일 디스크립터를 차지하므로 다 쓴 뒤에는 반드시 닫는다.

---

참고:
- [Java SE 21 API - ServerSocket](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/ServerSocket.html)
- [Java SE 21 API - Socket](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/Socket.html)
- [RFC 9293 - Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [Linux man page - accept(2)](https://man7.org/linux/man-pages/man2/accept.2.html)
- [Linux man page - listen(2)](https://man7.org/linux/man-pages/man2/listen.2.html)
