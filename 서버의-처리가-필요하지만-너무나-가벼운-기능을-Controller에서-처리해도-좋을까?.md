로그인 ID 중복 확인 기능을 구현하려고 하니 코드가 너무 단순해서 굳이 Service까지 가야하나 싶은 생각이 들었다.  
그리고 코드를 작성해 보았는데...

<img width="583" alt="image" src="https://github.com/user-attachments/assets/4b966d34-fc08-4a64-8616-6ca385a7bff1">

작성하고 보니까 코드만 봐도 아닌거 같다는 생각이 들었다.  
service에서 repository에 접근한 다음 가져온다라..  
service까지 내려가지 않고 controller에서 바로 처리하는 것은 좋다만 책임분리가 너무 안되는 것 같다.  
그리고 이 상태면 Optional로 감싼 상태임에도 NullPointerException이 터지는 것을 볼 수 있다.  
왜 인지 보아하니  
<img width="1049" alt="image" src="https://github.com/user-attachments/assets/a8ac75dd-3cf8-4707-a4bf-5fbb04b51bf5">

UserRepository가 null인 것을 확인 할 수 있었다.  
왜 인지는 내일 이어서