# 코드
## main.ms

```javascript
msg('Hello World!') // 콘솔에 Hello World 라는 메세지를 출력합니다.

bind(player_join, null, null, @e) { // player_join 이라는 이벤트의 리스너를 등록합니다.
    msg('Hello World!') // 접속한 플레이어에게 Hello World 라는 메세지를 출력합니다.
}
```

# 설명

bind() 는 이벤트를 받는 리스너를 등록하는 함수입니다. [이곳에서 함수 인수와 설명을 확인할 수 있습니다.](https://steakteam.github.io/CommandHelper-Docs/API.html#EventBinding)

msg() 는 메세지를 보내는 함수로, 보낼 대상을 자동으로 선택합니다. 예로 플레이어와 관련된 이벤트에서 사용한다면 그 플레이어에게, 마땅한 대상이 없다면 콘솔로 메세지를 보냅니다.