## 💥 문제의 원인
다수의 유저가 동시간대에 하나의 상품을 구입할 때, 재고 처리에서 동시성 문제가 발생되었다.

## 🛠 해결
동시성 문제를 해결하기 위해 MySQL에서 Pessimistic Lock을 거는 방법과 Redis에서 Redisson Lock을 고려하였다. 자바에서 제공되는 방법들은 MSA에서 일관성을 보장할 수 없기 때문에 아예 제외하였고, Optimistic Lock과 Lettuce Lock은 지금 해결하려고 하는 재고 처리 로직이 충돌이 빈번하므로 사용하기에 알맞지 않다고 판단하여 제외하였다.

Pessimistic Lock과 Redisson Lock 중 하나를 선택하는 기준은 성능에 두었다. 보통 Redisson Lock이 성능이 좋지만 ...

그런데 Lock을 걸어야 하는 로직은 단순히 하나의 상품의 수량을 업데이트하는 것으로 ...

> 수정 중...