# used_market

지역과 분류를 정해 물건을 올리고, 마음에 드는 글에 찜을 누르는 **중고 거래 게시판**입니다. 2021년 12월부터 2022년 2월까지 만들었고, 배포했던 사이트는 지금 열리지 않습니다.

## 주요 기능

| 구분 | 내용 |
|---|---|
| 회원 | 가입(이메일·닉네임 중복 확인), 로그인, 로그아웃 |
| 글 | 목록, 상세 보기, 등록(제목·내용·분류·가격·지역) |
| 이미지 | 글마다 여러 장 올리기 |
| 찜 | 글에 찜하기와 취소 |

상세 보기와 글 등록은 로그인해야 쓸 수 있습니다.

## 기술 스택

Node.js, Express, EJS, MySQL(`mysql2`), multer

## 시작하기

**필요한 것:** Node.js, MySQL

1. MySQL에 `user`(회원), `post`(글), `images`(글의 이미지), `love`(찜) 테이블을 만듭니다. 테이블을 만드는 SQL은 저장소에 없어 [app.js](app.js)와 [routes/user.js](routes/user.js)의 쿼리를 보고 만들어야 합니다.
2. 프로젝트 폴더에 `db.json`을 만듭니다. `keypair`는 비밀번호를 해시할 때, `secret`은 세션에 쓰는 값입니다.

   ```json
   {
     "host": "localhost",
     "port": 3306,
     "user": "사용자",
     "password": "비밀번호",
     "database": "DB 이름",
     "keypair": "임의의 긴 문자열",
     "secret": "임의의 긴 문자열"
   }
   ```

   이 저장소에는 `.gitignore`가 없으니 `db.json`을 커밋하지 않도록 주의합니다.

3. 이미지를 저장할 `public/images` 폴더를 만듭니다.
4. 서버를 켜고 `http://localhost:3000`을 엽니다. `multer`는 `package.json`에 빠져 있어 따로 설치합니다.

   ```bash
   npm install
   npm install multer
   npm start
   ```
