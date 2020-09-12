1. 데이터베이스 생성
create database study

2. 사용자 생성
use mysql;
create user '사용자명'@'%' identified by '비밀번호';

3. 사용자 권한
모든 권한을 줄려면 all을 특정 권한을 선택적으로 주고 싶다면 여러 권한을 입력하면 된다.
grant 권한 privileges on DB이름.* to '사용자'@'%';
grant select, insert, update, delete on study.* to 'study'@'%';


