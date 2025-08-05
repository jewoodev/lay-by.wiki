재고가 2개 남은 상품을 10명의 유저가 동시에 구입 하게 될 때 동시성 문제가 발생되었다. 이 문제를 해결하기 위해 Lock이 사용되었고, 서버 구조가 MSA 인 점과 재고 처리 로직에 생기는 충돌의 빈번도를 고려해 Pessimistic Lock과 Redisson Lock을 해결 방안으로 선택하였다. 

그리고 올바른 기술적 의사결정을 위해 두 Lock 이외에 Lettuce Lock도 성능을 테스트하여 비교하였다.

![lock-graph.png](https://github.com/jewoodev/lay-by/blob/main/docs/lock-graph.png?raw=true)

예상되었던 대로 멀티쓰레드 환경에서 Redisson Lock이 가장 뛰어난 성능을 보였다.   
Lettuce Lock은 스핀락에서 생겨나는 오버헤드 때문에 Redisson Lock에 비해 Latency가 더 있는 것이 확인되고, MySQL은 디스크 기반인 만큼 느리지만 싱글 쓰레드로 작동하는 Redis보다 쓰레드 갯수가 늘어날 때 성능이 향상되는 것이 확인되었다.   
쓰레드 수를 1로 고정했을 땐 Lettuce Lock에서 락경합이 일어나지 않기 때문에 성능이 가장 뛰어난 모습을 보였다. Redisson Lock은 이에 비해 조금 나쁜 결과가 나왔는데, Redisson 라이브러리의 내부 코드를 기반으로 원인을 찾아보면 아래와 같다.   

1. Redisson Lock은 Java의 semaphore를 사용해 공유자원을 점유함으로써 Redis I/O 부하를 줄인다.
2. 위의 구조로 subscribe한 쓰레드에 메세지를 보냄으로써  락 해제 여부를 알리는 로직이 있는데, Lettuce Lock은 이러한 로직이 없기 때문에 성능이 더 뛰어날 수 밖에 없다.

