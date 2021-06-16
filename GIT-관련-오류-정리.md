# nothing to fetch 에러 
- pull 또는 fetch를 수행하였는데 nothing to fetch라는 오류메시지와 함께 작업한 내용을 받아오지 못하는 경우. 
- [작업방법](https://d-e-v.tistory.com/5) 
- 링크를 참고해서 fetch를 등록해주시고 다시 team-pull 을 진행해주시면 정상적으로 작동됩니다. 

# non-fast forward 에러 
- push & commit 을 하였는데 push가 되지 않고 이러한 오류 메시지가 발생하는 경우. 
- 원인 : git 저장소에 있는 내용이 현재 local 저장소에 있는 것보다 더 최신인 경우에 발생합니다. 
(작업을 현재 local 컴퓨터가 아닌, 다른 곳에서 작업을 하고 commit & push 를 진행한 경우)
- 해결 방법 
    - pull 로 일단 땡기고 conflict난 파일에 대한 수정작업을 진행한다.
    - 그리고 다시 push를 해준다. 

- 다른 해결방법(참고)
   -[참고링크1](https://dogcowking.tistory.com/417)