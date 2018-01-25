데이터베이스를 만드는 것은 간단한 명령어로 할 수 있습니다.

~~~
MariaDB [(none)]> create database if not exists databasename;
Query OK, 1 row affected (0.00 sec)
~~~

databasename에는 만들고자 하는 데이터베이스의 이름을 적어줍니다.<br>

여기에서 if not exists를 생략할 수도 있습니다.<br>
if not exists는 문자 그대로 "존재하지 않는다면" 생성을 하겠다는 의미입니다.<br>

동일한 이름의 데이터베이스가 없을 경우에는 이 문구를 삽입하든 안하든 별 차이가 없습니다.<br>

하지만 만약 동일한 이름의 데이터베이스가 있을 경우에 삽입했을 경우를 살펴보겠습니다.

~~~
MariaDB [(none)]> create database if not exists samename_database;
Query OK, 0 rows affected, 1 warning (0.00 sec)
~~~

위에 보시는 바와 같이 쿼리는 진행이 되고, 1개의 경고가 있다라고 하고 종료됩니다.

이번에는 반대로 if not exists를 제외했을 경우에의 상황을 살펴보겠습니다.

~~~
MariaDB [(none)]> create database samename_database;
ERROR 1007 (HY000): Can't create database 'samename_database'; database exists
~~~

이번에는 ERROR 1007을 출력하게 됩니다.
ERROR를 보는 상황을 원하지 않을 경우에는 적절히 if not exists를 활용하여 만드는 것이 좋을 것 같습니다.