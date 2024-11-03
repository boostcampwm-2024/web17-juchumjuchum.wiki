|분야|작성자|작성일|
|:----:|:-----:|:-----:|
|인프라|김성환|24년 10월 30일|

## 가입

- 먼저 가입한 다음 IAM 처럼 서브 계정을 만들자.

<img width="1117" alt="스크린샷 2024-10-30 오후 1 47 43" src="https://github.com/user-attachments/assets/81a62341-bddc-40ea-9d5d-ecefd460305c">

- 가입 되면 위와 같은 화면이 나옵니다.
- compute - server에서 +서버 생성 을 선택한 다음, 생성 콘솔에서 선택합니다
    - 이때, 기존으로 할 경우 g3가 선택이 되지 않으므로 신규 콘솔화면으로 선택합니다.

<img width="1103" alt="스크린샷 2024-10-30 오후 1 48 29" src="https://github.com/user-attachments/assets/c1d7b652-a881-461b-b2e0-850b63918df5">

<img width="1097" alt="스크린샷 2024-10-30 오후 1 49 53" src="https://github.com/user-attachments/assets/b0ea6694-a504-44bd-a187-571ce4745a9d">

- 위와 같이 이미지가 뜹니다.
- ubuntu는 비교적 사용하기 용이하고, rocky는 서버로 용이하게 설정되어 있습니다.
    - [Rocky](https://www.google.com/search?q=rocky&sourceid=chrome&ie=UTF-8)
    - 우분투는 최신 소프트웨어를 비교적 쉽게 다운받을 수 있습니다. rocky는 안 써봤네요 ㅎㅎ…
    - 데비안 계열은 비교적 최신 소프트웨어를 다운받기 어렵고(deb  사용시) 장점은 업데이트했을 때 문제가 발생하는 경우가 적다는 점.
    - 단점은 최신 소프트웨어가 deb에 업로드되어 있지 않다면 보안 위협때문에 시급히 업로드하기 어려운 단점이 있다.
    - [Open SSH 취약점](https://m.boannews.com/html/detail.html?idx=131054)
        - 이때문에 가용하는 서버를 내리고, open ssh 를 수정하는 데에 시간이 걸렸다.

<img width="1074" alt="스크린샷 2024-10-30 오후 1 57 11" src="https://github.com/user-attachments/assets/2fa80a7b-b914-4b3c-a264-6e629cd450ae">
        
- 위와 같은 화면에서 생성할 것들이 보인다.
    - VPC, Subset을 설정하고, 이후 서버 스펙을 결정한다.
        
<img width="534" alt="스크린샷 2024-10-30 오후 1 57 55" src="https://github.com/user-attachments/assets/41301d7e-b3dc-49f3-a2d8-8f1f35975b92">
        
- micro는 계정당 하나로 제한되어 있는 서버이다.
  - aws 마이크로와 유사하다.
            
<img width="831" alt="스크린샷 2024-10-30 오후 1 59 25" src="https://github.com/user-attachments/assets/8db648c0-d2f6-4a7e-a84b-e11e82642794">
            
- 보통 standard 추천하는 데, 생각보다 가격이 비싼 편이다.
  - aws ec2 large와 비슷하다.
    
- 이후 pem을 다운받은 후 접속한다.
    - ncloud의 경우 pem말고도 비밀번호가 필요하다.
    
<img width="185" alt="스크린샷 2024-10-30 오후 2 16 59" src="https://github.com/user-attachments/assets/3bad8e91-f437-4c97-88f3-598388ecaa89">
    
- 서버 관리 및 설정 변경 - 관리자 비밀번호 확인

```zsh
chmod 400 ??.pem
ssh -i ??.pem (user)@(ip 주소)
#이후 ssh 확인 -> yes
root
#비밀번호 입력
```

<img width="798" alt="스크린샷 2024-10-30 오후 1 43 39" src="https://github.com/user-attachments/assets/102ef24f-267c-43e5-9e37-d9bbd7d78bbc">

- 위와 같은 창이 나오면 완료!