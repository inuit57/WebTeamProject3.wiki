# 자료 정리용 
- [참고자료1](https://nobase2dev.tistory.com/25)
: STOMP 작동 방식에 대한 흐름이 잘 정리되어있습니다. 

- [참고자료2](https://technote-mezza.tistory.com/64)
: Spring Legacy Project에서 socket 설정

- [참고자료3](https://hdhdeveloper.tistory.com/30)
: Spring Legacy Project에서 socket 설정하는 다른 방법? 

## 채팅방 여러 개 관리시 참고
- [참고자료1](https://sup2is.github.io/2019/06/21/websocket-2.html) 
```
사실 주의깊게 살펴볼 부분이 여기인것같다. 공홈의 예제랑 조금 다른부분이 있다. 
일단 @RequestMapping에서나 사용할법한 {}가 @MessageMapping(“/chat/{room}/{name}”) 에서도 들어가 있다. 
Web에서 사용할때는 @PathVariable을 사용하지만 @MessageMapping에서 추출할 때는 @DestinationVariable을 사용한다.
```