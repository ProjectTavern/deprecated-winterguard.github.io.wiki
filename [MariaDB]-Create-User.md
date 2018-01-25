MariaDB에서 User 계정을 생성하는 방법은 MySQL과 동일합니다.

~~~
MariaDB [(none)]> create user 'username'@'localhost' identified by 'password';
Query OK, 0 rows affected (0.00 sec)
~~~

username은 사용할 계정 이름을 넣는 위치입니다.<br>
password는 사용할 비밀번호를 넣을 위치입니다.<br>
둘다 ' '를 포함시켜 삽입해야 합니다.

특별히 주의해야할 점은 없지만, 'username' @ 'localhost' 로 분리가 되어있음을 주의하자.<br>
'username@localhost'로 잘못 작성하면 실행되지 않고 오류가 나게 된다.

사용자 생성이 끝나고 나면 권한을 부여해주어야 한다.

~~~
MariaDB [(none)]> grant all privileges on databasename.* to username@localhost;
Query OK, 0 rows affected (0.00 sec)
 
MariaDB [(none)]> flush privileges;
Query OK, 0 rows affected (0.00 sec)
~~~

databasename은 미리 생성해 둔 데이터베이스의 이름을 입력합니다.<br>
username에는 미리 생성해 둔 유저 계정의 이름을 입력합니다.<br>
아까와는 다르게 username과 localhost에 ' '를 삽입하지 않습니다.<br>

이렇게 권한을 주는 설정까지 모두 끝났다면 확인을 해볼 차례입니다.

~~~
MariaDB [(none)]> exit
Bye

$ mysql -u username -p
Enter password:[*]
~~~

username에 계정 이름을 넣고 password에 앞서 설정했던 비밀번호를 입력하고 접속이 되면 성공입니다.