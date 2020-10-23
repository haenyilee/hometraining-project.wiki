---
sort: 1
--- 

# 함께 도전해요


## 기초 셋팅
- [ ] if 분기 사용해서 xml 파일 내 경로 수정하기

## 기능별 구현 현황
### 1. 도전 목록
- [x] 사진 출력하기
  - [ ] 스크린샷 2020-10-19 오전 10.32.2111.png는 불러오지 못하는 이유는? >> 공백 제거하고 넣어보기
- [x] 페이지 나누기
  - [x] page null값일때 1페이지로 안넘어감
- [ ] 카테고리 나누기
- [ ] 유효하지 않은 데이터 입력하면 글쓰기 못하게 제한하기


### 2. 새 도전 만들기
- [x] poster 폴더 연동
- [x] 템플릿 선정
- [ ] 도전 종료일이 min값이 도전 시작일이 되도록 하기
- [ ] SYSDATE가 하루전 날짜로 들어감 (보류 : 10/22는 잘 넘어감)
- [x] 오라클 컬럼에는 start_day로 되어 있고, mapper랑 model에서는 db_start_day로 넣었는데 값이 insert되는 이유가 궁금함!
  - Mybatis가 mapper 문장에서  #{db_start_day}부분과 vo에서 db_start_day를 매칭한 뒤,
  - 기존 insert쿼리문장이 값 순서대로 작성하면 컬럼에 맞게 삽입되기 때문에 parameterType과 컬럼명이 일치하지 않아도 값이 들어가게 되는 것임


### 3. 도전 상세페이지
- [ ] 참여하기 버튼 추가
- [ ] 인증하기 버튼 추가

### 4. 도전 수정하기
- [ ] 이미 시작된 도전은 수정 불가능

### 5. 도전 삭제하기
- [ ] 이미 시작된 도전은 삭제 불가능

### 6. 도전 마이페이지
- [ ] 내가 참여한 도전 목록
- [ ] 도전 성공률 
- [ ] 도전 참여율

### 7. 도전 랭킹
- [ ] 참여 인원 수 높은 도전 방 랭킹
- [ ] 참여율 높은 도전 방 랭킹
- [ ] 오래 지속중인 도전 방 랭킹

## DB 설계

### 1. 회원 테이블

```oracle
CREATE TABLE home_user
(
	id       VARCHAR2(300) NOT NULL,
	pwd      VARCHAR2(200) NOT NULL,
	name     VARCHAR2(200) NOT NULL,
	email    VARCHAR2(300),
	gender   VARCHAR2(200) NOT NULL,
	birthday DATE,
	phone    VARCHAR2(300) NOT NULL,
	address  VARCHAR2(500) NOT NULL,
	admin    VARCHAR2(200) NOT NULL,
	hit      NUMBER,
	home_level    VARCHAR2(300),
	CONSTRAINT PK_home_user PRIMARY KEY(id)
);

INSERT INTO home_user VALUES(
    'haenyi',
    '1234',
    '이해니',
    'nee1202@naver.com',
    '여자',
    '1993-12-02',
    '010-2121-7514',
    '경기도 고양시 덕양구',
    'N',
    0,
    '초보'
);

INSERT INTO home_user VALUES(
    'participant',
    '1234',
    '참가자',
    'nee1993@daum.com',
    '여자',
    '1993-12-02',
    '010-2121-7514',
    '경기도 고양시 덕양구',
    'N',
    0,
    '초보'
);

```

### 2. 도전 테이블

```oracle
drop table Challenge;
CREATE TABLE Challenge
(
	Challenge_no NUMBER        NOT NULL,
	cate         VARCHAR2(500) NOT NULL,
	start_day    DATE          NOT NULL,
	title        VARCHAR2(500) NOT NULL,
	limit        NUMBER        NOT NULL,
	poster       VARCHAR2(500),
	content      VARCHAR2(500),
	id_leader    VARCHAR2(300) NOT NULL,
	CONSTRAINT PK_Challenge  PRIMARY KEY (Challenge_no)
);

ALTER TABLE Challenge 
	ADD CONSTRAINT FK_User_TO_Challenge
		FOREIGN KEY (id_leader)
		REFERENCES home_user  (id);

ALTER TABLE challenge ADD end_day DATE;
ALTER TABLE challenge ADD regdate DATE DEFAULT SYSDATE;
ALTER TABLE challenge ADD period NUMBER;

CREATE SEQUENCE challenge_no_seq INCREMENT BY 1 START WITH 1;
COMMIT;

INSERT INTO challenge 
VALUES(
1,'
food',
'2020-10-05',
'저탄고지 식단 도전',
'30',
'https://lh3.googleusercontent.com/proxy/TSs5eYZGwdhsBOurf1892oXEmS1W9QgG_aYG9pJlYD4Gz3eQKHCHF2hqFIeIyegqlUoPC_qtYwPFZE0rQ-dwSa7VA8ulZwd5OLMhZWo2Z3OnMo88n9syA1eUp0i4',
'저탄고지 식단 함께 도전해요!',
'haenyi',
'2020-10-10'
);
```

### 3. 도전 참여자 테이블

```oracle
CREATE TABLE Challenge_Participation
(
	Challenge_no NUMBER        NOT NULL,
	Challenge_id VARCHAR2(500) NOT NULL,
	CONSTRAINT PK_Chaalenge_Participation  PRIMARY KEY (Challenge_id)
);
ALTER TABLE Challenge_Participation
	ADD CONSTRAINT FK_TO_Challenge
		FOREIGN KEY (Challenge_no)
		REFERENCES Challenge  (Challenge_no);

ALTER TABLE Challenge_Participation ADD regdate DATE;
COMMIT;
```

### 4. 도전 인증 테이블

```oracle
CREATE TABLE Challenge_Certified
(
	Challenge_no NUMBER        NOT NULL,
	poster       VARCHAR2(500),
	Certified_date         DATE         ,
	Certified_check        VARCHAR2(500),
	Certified_no NUMBER        NOT NULL,
	CONSTRAINT PK_Challenge_Certified PRIMARY KEY (Certified_no)
);
ALTER TABLE Challenge_Certified
	ADD CONSTRAINT FK_Challenge_TO_Challenge
		FOREIGN KEY (Challenge_no)
		REFERENCES Challenge  (Challenge_no);
```









