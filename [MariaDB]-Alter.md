[초보개발자 이야기](http://ra2kstar.tistory.com/3)

### 테이블 형식 변경하기
~~~
// Engine 사용
ALTER TABLE 테이블명 ENGINE=형식;

// Type 사용
ALTER TABLE 테이블명 TYPE=형식; 
~~~

### 테이블 이름 변경하기
~~~
ALTER TABLE 테이블명 RENAME 바꿀이름

RENAME TABLE 테이블명 TO 바꿀이름
~~~

### 테이블에 컬럼 추가하기
~~~
// 테이블의 마지막에 컬럼 추가하기
ALTER TABLE 테이블명 ADD COLUMN 컬럼이름 컬럼타입;

// 테이블의 지정한 컬럼 뒤에 컬럼 추가하기
ALTER TABLE 테이블명 ADD COLUMN 컬럼이름 컬럼타입 AFTER 컬럼이름;

// 테이블의 가장 앞에 컬럼 추가하기
ALTER TABLE 테이블명 ADD COLUMN 컬럼이름 컬럼타입 FIRST;
~~~

### 컬럼 삭제하기
~~~
ALTER TABLE 테이블명 DROP COLUMN 칼럼이름
~~~

### 칼럼 변경
~~~
ALTER TABLE 테이블명 MODIFY 컬럼이름 새컬럼타입

ALTER TABLE 테이블명 CHANGE 컬럼이름 새컬럼이름 새컬럼타입
~~~


### 인덱스에 새항목 추가 
~~~
ALTER TABLE 테이블명 ADD INDEX(컬럼이름);
~~~


### 인덱스 삭제 
~~~
ALTER TABLE 테이블명 DROP INDEX 컬럼이름;

DROP INDEX 인덱스이름 ON 테이블명;
~~~


### 기본키(Primary Key) 지정하기 
~~~
ALTER TABLE 테이블명 ADD PRIMARY KEY(칼럼이름) 컬럼이름
~~~

### 기본키(Primary Key) 삭제
~~~
ALTER TABLE 테이블명 DROP PRIMARY KEY
~~~
