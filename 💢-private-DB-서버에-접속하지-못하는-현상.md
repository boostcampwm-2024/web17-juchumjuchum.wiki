# private DB 서버에 접속하지 못하는 현상
|분야|작성자|작성일|
|:----:|:-----:|:-----:|
|INFRA|김민수|24년 12월 03일|
## 개요

프로젝트를 진행하면서 DB 서버와 웹 관련 서버를 분리하기 위해 아래와 같이 2개의 인스턴스를 구성한 후 public 서버는 ws와 was 그리고 클라이언트 서버를 구성하도록 했고, private는 DB를 두었다.

<p align="center">
  <img src="https://github.com/user-attachments/assets/33f031e7-b4ad-41be-9ecf-f8cb72952d58" width="500">
</p>

하지만 간헐적으로 DB 서버가 갑자기 접속이 되지 않는 현상이 있었다. 해당 현상은 처음에는 mysql 서버가 다운이 되었다고 생각했지만, SSH로도 접속하지 못했다. 이때 보안 규칙이나 라우팅 테이블도 제대로 설정이 되어있었다.

## 방화벽 문제?

우선 가장 먼저 의심되어야 할 문제는 방화벽이었다. 인스턴스를 설치하면서 방화벽도 같이 설정되었다고 생각하였고 DB서버에 들어가서 직접 확인해보았다.

- iptables
<p align="center">
  <img src="https://github.com/user-attachments/assets/f310d5bd-f480-4b44-b918-3f624b4dc81f" width="700">
</p>

- firewall
<p align="center">
  <img src="https://github.com/user-attachments/assets/a532df55-e381-46c1-867a-1242db647d2f" width="700">
</p>

예상과는 달리 방화벽이 활성화가 되어있지 않았다.

## ncloud 문제?

이번에는 ncloud에서 의도적으로 막았다는 의심을 하게되었다. 의심을 한 계기는 다른 팀원 분께서 또 다른 인스턴스를 만든 후 해당 인스턴스를 우회한 후 DB 서버에 접근했을 때 접속이 잘 되었다고 했기 때문이다. 또한 일정 시간이 지난 후 다시 접속했을 때는 잘 되었다. 그로인해 ncloud에서 privte에 많은 네트워크 트래픽이 오가면 벤을 진행 했을거라 생각이 들었고, 고객센터에 한번 문의했었다.

하지만 ncloud도 문제가 아니었다.

<p align="center">
  <img src="https://github.com/user-attachments/assets/de6c0bef-5f2d-439e-9b74-18ff8bcd7049" width="700">
</p>

## 원인은 라우팅 테이블 설정

여러가지를 시도해 보았지만, 해결이 되지 않아서 좌절에 빠졌을 때, 이전에 학교 과제로 진행했던 라우팅이 생각이 났었고 관련 명령어를 통해 잘 연결이 되었는지 확인했다.

<p align="center">
  <img src="https://github.com/user-attachments/assets/148df2b8-4243-4c4a-b47e-87a6324d8d33" width="700">
</p>


확인해본 결과 직접적으로 내부 서버(192.168.96.100.6)에 접속하는 경로가 없어서 추가를 했다.

```tsx
ip route add [DESTINATION] via [GATEWAY] dev [DEVICE]
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/5590fe8b-e9b3-41e2-b065-8c9aa0f79936" width="700">
</p>

라우팅을 직접 연결하고 난 후 다시 접속했을 때 접속이 잘 된 것을 확인할 수 있었다.