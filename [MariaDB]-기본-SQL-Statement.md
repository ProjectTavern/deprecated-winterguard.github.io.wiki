### 데이터베이스 생성
~~~sql
CREATE DATABASE 데이터베이스명;
~~~

### 기본 데이터베이스 지정
~~~sql
USE 데이터베이스명
~~~

### 테이블 생성
~~~sql
CREATE TABLE 테이블명 ( 컬럼명 컬럼속성 PRIMARY KEY, 컬럼명 VARCHAR(20) );
~~~

### 테이블 삭제
~~~sql
DROP 테이블명;
~~~

### 데이터 입력
~~~sql
INSERT INTO 테이블명 VALUES ( 데이터값, 데이터값 );
~~~

### 데이터 조회
~~~sql
SELECT 컬럼명, 컬럼명 FROM mytable;
~~~

### 조건에 맞는 데이터 조회
~~~sql
SELECT 컬럼명, 컬럼명 FROM 테이블명 WHERE 컬럼명 = 데이터값;
~~~

### 데이터 수정
~~~sql
UPDATE 테이블명 SET 컬럼명 = 데이터값 WHERE 컬럼명 = 데이터값;
~~~

### 데이터 삭제
~~~sql
DELETE FROM 테이블명 WHERE 컬럼명 = 데이터값;
~~~

### 데이터베이스 삭제
~~~sql
DROP DATABASE 데이터베이스명;
~~~

### 테이블 이름 변경하기
~~~sql
ALTER TABLE 테이블명 RENAME 바꿀이름

RENAME TABLE 테이블명 TO 바꿀이름
~~~

### 테이블에 컬럼 추가하기
~~~sql
/* 테이블의 마지막에 컬럼 추가하기 */
ALTER TABLE 테이블명 ADD COLUMN 컬럼이름 컬럼타입;

/* 테이블의 지정한 컬럼 뒤에 컬럼 추가하기 */
ALTER TABLE 테이블명 ADD COLUMN 컬럼이름 컬럼타입 AFTER 컬럼이름;

/* 테이블의 가장 앞에 컬럼 추가하기 */
ALTER TABLE 테이블명 ADD COLUMN 컬럼이름 컬럼타입 FIRST;
~~~

### 컬럼 삭제하기
~~~sql
ALTER TABLE 테이블명 DROP COLUMN 컬럼이름
~~~

### 컬럼 변경
~~~sql
ALTER TABLE 테이블명 MODIFY 컬럼이름 새컬럼타입

ALTER TABLE 테이블명 CHANGE 컬럼이름 새컬럼이름 새컬럼타입
~~~


### 인덱스에 새항목 추가 
~~~sql
ALTER TABLE 테이블명 ADD INDEX(컬럼이름);
~~~


### 인덱스 삭제 
~~~sql
ALTER TABLE 테이블명 DROP INDEX 컬럼이름;

DROP INDEX 인덱스이름 ON 테이블명;
~~~


### 기본키(Primary Key) 지정하기 
~~~sql
ALTER TABLE 테이블명 ADD PRIMARY KEY(컬럼이름) 컬럼이름
~~~

### 기본키(Primary Key) 삭제
~~~sql
ALTER TABLE 테이블명 DROP PRIMARY KEY
~~~

### 테이블 형식 변경하기
~~~sql
/* Engine 사용 */
ALTER TABLE 테이블명 ENGINE=형식;

/* Type 사용 */
ALTER TABLE 테이블명 TYPE=형식; 
~~~
