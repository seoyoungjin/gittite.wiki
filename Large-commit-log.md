getCommits() 함수에 start 와 number argument를 구현한다.

1. 초기에 0..BatchCount 만큼의 log를 로드한다.
2. infinitescroll 로 onLoad() 요청시 다음 BatchCount 만큼 로드한다.

큰 log를 다른 방법으로 구현할 수 있겠지만 아주 과거의 log까지
볼일은 없기 때문에 이 정도면 충분하다.

Note

1. stop next loading to prevent repeating request.
```
onLoad(done) {
  ...
  if (...) {
    done(true)
  }
  else {
    done()
  }
}
```

2. resume infinite scroll

```
(this.$refs.historyList as any).resume()
```