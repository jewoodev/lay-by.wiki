## ✨ 문제가 생겨난 경위
JWT 토큰을 발행하는 API의 코드 시작 부분에 클라이언트가 입력한 Username과 Password가 DB 데이터와 일치하는지 확인하는 로직을 추가한 후에  
AuthenticationManagerBuilder.getObject().authenticate(authenticationToken); 에서 아무 결과는 주지 않고 401 상태만을 반환하며 API 동작이 끝나는 문제가 발생되었다. 


[해당 코드 링크](https://github.com/jewoodev/lay-by/commit/963e72906c42cc4206e8c77129bc9e4540e2a135#diff-8bfc32472f0138bf35ccb21040044f2b222ecb34ca852b62048c202f4a7a00c4)

디버깅을 통해 알아낼 수 있는 정보는 authenticate() 메서드를 타고 동일한 메서드 레이어를 루프를 돌듯이 왔다갔다 하다가 아무 결과 없이 401 상태만을 반환한다는 것이었다. 그리고 업데이트가 된 부분이 변경점이 해당 메서드에 어떤 영향을 주기 어려운 상황이라 원인 파악이 어렵다고 판단되었다.

## ✨ 해결 방법
앞서 경위에서 원인을 파악하기 어렵다는 걸 확인하여서 AuthenticationManagerBuilder 자체를 사용하지 않음으로써 문제를 해결하려고 했다. 