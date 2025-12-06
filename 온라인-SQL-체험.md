# 1. 실습 환경 캡처
* 사이트 접속 및 MySQL 선택 확인 화면
<img width="296" height="42" alt="11" src="https://github.com/user-attachments/assets/8b3ea7a8-4705-478e-80d0-2ada8b245c10" />

# 2. SQL 실행 결과 캡처
## 1) 테이블 구조 이해
* A-1. 구조 확인
<img width="1861" height="197" alt="2" src="https://github.com/user-attachments/assets/8ef40523-140d-4d3d-bfff-c5cb2fcace27" />

* A-2. 전체 조회
<img width="1873" height="600" alt="3" src="https://github.com/user-attachments/assets/361bffba-3fda-4338-8b8d-4fa779bbddbc" />

## 2) 데이터 조작 언어 실습
* B-1 데이터 입력
<img width="1851" height="267" alt="4" src="https://github.com/user-attachments/assets/e909ecff-fadd-4989-a35d-14a855910cfa" />

* B-2. 데이터 수정
<img width="1853" height="263" alt="5" src="https://github.com/user-attachments/assets/77d683c0-0a63-465f-8b27-d16f2e498e70" />

* B-3. 데이터 조회
<img width="1848" height="205" alt="6" src="https://github.com/user-attachments/assets/95e744ee-8c78-4062-9c43-28bbc3e4647c" />

* B-4. 데이터 삭제
<img width="1848" height="208" alt="7" src="https://github.com/user-attachments/assets/23d2055f-bef2-4438-99a2-bd9fbdb79f70" />


# 3. 개념 정리
## 1) 관계 스키마 vs 속성
* 관계 스키마
> 테이블의 전체적인 구조를 정의하고 그 안에는 속성으로 구성 되어있다. 
* 속성
> 관계 스키마를 구성하고 있는 개별적인 요소이다. 테이블의 열에 위치한다. ex) 학번, 이름, 학과  
## 2) DROP vs DELETE
* DROP
> 테이블을 그대로 삭제시키는 명령어이며 다시 되돌릴 수 없다.
* DELETE
> 실습처럼 특정 데이터 행을 삭제하는 작업에 사용하며 ROLLBACK을 사용해 다시 되돌릴 수 있다.