샤드 Shard

[Refer](http://tech.kakao.com/2016/07/01/adt-mysql-shard-rebalancing/)

1월 25일자 신작 듀랑고의 서버가 폭발하면서 아래와 같은 에러 문구를 출력하였다.

![디비펑](https://github.com/ClassOrder/classorder.github.io/blob/master/assets/Sharding/durangoPung.jpg)
* "pymysql" 문구가 들어간 것으로 보아 대부분 Python 서버와 MySQL을 사용한다는 것을 추측하고 있다.

![디비펑2](https://github.com/ClassOrder/classorder.github.io/blob/master/assets/Sharding/durangoPung2.jpeg)
* Deadlock이 걸려있는 것을 확인해 볼 수 있다.
* AWS를 사용한다고 한다.

소문을 듣고 검색을 하다보니 [OKKY]()에서 이 내용을 확인하게 되었다.<br>
여기서 이야기하고 싶은 Sharding에 대해서는 이야기로는 주워 들어 대강 어떤 것이다라는 것 정도만 알고 있었는데, [zepinos님의 댓글](https://okky.kr/article/438578?note=1366018)을 보고 포스팅을 해놓고 가끔 환기를 시키고 싶다는 생각이 들었다.

카카오에서 [Shard 데이터 재분배 전략](http://tech.kakao.com/2016/07/01/adt-mysql-shard-rebalancing/)에 대해 포스팅 올린 게 있어 많은 가르침이 되었다.