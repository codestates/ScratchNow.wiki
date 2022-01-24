## Cooperation Rules and Daily Routine
* 팀원 간 커뮤니케이션은 디스코드 채널과 게더타운 오피스에서 진행한다.
  * 하루 일정이 시작되면 식사 및 휴식 시간을 제외하고는 게더타운 오피스에서 작업한다.
  * 회의를 진행해야 하는 시간이 아니면 카메라와 마이크 on/off는 자율적으로 한다.
  * 공용 노션 보드에서 팀 스케줄, 회의록, 진행 상황, To Do List, 개발 참고 사항 등을 공유하고 활용한다.
* 팀원 컨택 가능 시간
  * 주중: 09:00 ~ 22:00
  * 주말: 토 11:00 ~ 18:00 / 일 13:00 ~ 21: 00 
* 일과 시간
  * 기본 일정은 아래 테이블을 따르되, 개별 작업 도중 필요한 휴식은 자유롭게 갖는다. (단, 맡은 태스크 납기를 지킬 수 있다는 전제가 있어야 한다.)
  * 개별 작업 시간 도중 의논이 필요한 경우에는 아래 회의 종류를 참고한다.
  * 프로젝트 진행 기간 동안 아래 일정을 최우선 순위로 두고 전체 미팅 및 작업에 참여한다.
  * 불가피한 개인 사정이 생길 경우 팀원들에게 사전에 양해를 구하고 필요 시 태스크 조정을 의논한다.
    |시간|내용|
    |:-:|:-:|
    |~ 09:00|출석|
    |09:10 ~ 09:30|Stand Up meeting|
    |09:30 ~ 12:00|개별 작업|
    |12:00 ~ 13:00|점심|
    |13:00 ~ 18:00|복귀 확인 및 개별 작업|
    |18:00 ~ 20:00|저녁 및 휴식|
    |20:00 ~ 23:00|복귀 확인 및 개별 작업 & KPT|
    |23:00 ~|개별 작업(필요한 경우)|
* 회의
  * 항상 팀원들의 의견에 경청하며 의사소통을 한다.
  * 의견 전달 시 솔직하게 표출하되 상대방을 존중하는 표현을 함께 사용한다.
  * 팀원 간 이견 발생 시 의사 결정은 다수결로 진행하고, 동률일 경우 해당 기능 개발 담당자의 의견을 존중한다.
  * 회의 중 의견 차이로 좋지 못한 분위기가 조성될 경우, 갈등 방지를 위해 모든 채팅어 끝에 '용'어체와 ❤️를 붙여 대화한다. ex) 이건 어떤가용❤️, 이렇게 하셔야용❤️
  * 회의 종류 및 일정
    * Stand Up: 매일 오전 9시 10분부터 최대 20분 진행 (어제 이슈 공유, Git Merge, 오늘 작업 목표, 특이사항)
    * KPT: 오전 KPT 미팅로그 공유 일정이 있는 전날 오후 10시 진행
    * SR 기획: 초반 상시 진행 및 주기적인 휴식 포함
    * 임시 회의: 함께 의논이 필요하거나 필요한 자료를 여러 사람에게 요청해야 하는 경우 팀원들에게 밋업이 가능한지 선 요청
* 멤버별 Not To Do 다짐
  * 김제완
    * 회의하다가 "어?!"를 하지 않겠습니다.
  * 백민기
    * 팀원들과 약속된 휴식 시간을 칼같이 지켜 공지나 태스크 관련 얘기를 하지 않겠습니다.
  * 이상석
    * 프로젝트 기간 동안 새벽에 해외 축구 경기를 보지 않겠습니다.
  * 정선우
    * 무엇이든 Delete를 누르지 않겠습니다.
* 기타
  * Github Repository(로컬 제외) 관련해서 삭제나 수정을 해야할 경우, 화면 공유한 상태로 모든 팀원이 보면서 진행한다.
  * 주어진 태스크를 책임감 있고 성실하게 수행한다.
    * '누군가는 하겠지.'라는 안일한 생각을 가지지 않는다.
    * 작업 중 모르는 부분이 생기면 검색을 통해 셀프 핸들링을 우선시하고, 그래도 해결이 어려울 경우 주저하지 않고 팀원들에게 도움을 요청한다.
    * 도움을 요청받은 팀원들은 문제를 해결하기 위해 최선을 다해 도와준다.
  * 프로젝트 팀 운영에 있어 건의 사항은 자유롭고 적극적으로 제안하고 팀원들과 함께 규칙으로 지정한다.
  * 진행하면서 에러 사항이 있다면 팀원들과 공유해서 해결하고, 필요하다면 팀장에게 1:1 대화를 요청한다.
  * 프로젝트 진전도 중요하지만 개인 건강 관리에 소홀히 하지 않는다.
  * 하루 중 식사와 충분한 수면 시간은 지킨다.
## Work Rules
### Lint 규칙
  * VScode 설정
    * VSC Settings ⇒ Format on save ⇒ check true
    * VSC Settings ⇒ Tab size ⇒ 2
  * .prettierrc
```
{ "singleQuote": true, "printWidth": 200 }
```
  * .eslint
```
{  "parser": "babel-eslint",  "parserOptions": {    "ecmaVersion": 6,    "sourceType": "module",    "ecmaFeatures": {      "jsx": true    }  },  "plugins": ["react", "import", "node", "promise", "standard", "react-hooks"],  "settings": {    "react": {      "createClass": "createReactClass",      "pragma": "React",      "version": "detect"    }  },  "env": {    "browser": true,    "node": true,  },  "extends": [    "eslint:recommended",    "plugin:react/recommended",  "plugin:prettier/recommended"],  "rules": {    "react-hooks/rules-of-hooks": "error",    "react-hooks/exhaustive-deps": "warn",    "no-console": "error"  }}
```
### Ver 관리
* Node.js & npm ver
  * Node.js: 16.13.2
  * npm: 8.3.1
* Front dependencies & devdependencies ver
  * axios: 0.25.0
  * react: 17.0.2
  * react-dom: 17.0.2
  * react-router-dom: 6.2.1
  * react-redux: 7.2.6
  * styled-components: 5.3.3
  * nodemon: 2.0.15
* Back dependencies & devdependencies ver
  * axios: 0.25.0
  * cookie-parser: ~1.4.4
  * cors: 2.8.5
  * dotenv: 14.2.0
  * express: ~4.16.1
  * express-session: 1.17.2
  * jsonwebtoken: 8.5.1
  * multer: 1.4.4
  * mysql: 2.18.1
  * mysql2: 2.3.3
  * sequelize: 6.13.0
  * sequelize-cli: 6.4.1
  * nodemon: 2.0.15

### 작업 파일명(components, styled-component 등) & 생성자명
* Pascal Case 사용
* 이외의 폴더는 Camel Case 사용
### 변수명
* Camel Case 사용
### API 요청
* kebab Case 사용
## Git Flow Rules
### Commit Message
* 제목과 본문을 한 줄 띄워 분리한다.
* 제목은 영문 기준 50자 이내로 작성한다.
* 제목 첫 글자를 대문자로 작성한다.
* 제목 끝에 `.`는 금지한다.
* 제목은 명령어로 작성한다.
* 본문은 50자마다 줄을 바꾼다.
* 본문은 어떻게 변경했는지보다 무엇을, 왜 변경했는지에 초점을 맞춘다.

### Branch 이름
|종류|사용 패턴|특징|
|:-:|:-:|:-:|
|main|main|배포 브랜치(production)|
|dev|dev|production 전 기본 개발 브랜치|
|feature|feature-c(클라이언트),s(서버),d(DB)-기능명|dev에 병합(PR)|
|hotfix|hotfix/issue No.|main에 병합|
### PR 형식
```
### PR 타입(하나 이상의 PR 타입을 선택해주세요)
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feat/login -> dev

### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다.    
    결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.
```

### Issue Template
* 제목
```
[issue type] title_yymmdd + Label
```
* 본문 양식은 Issues 탭에 New issue 작성 시 이슈 타입에 따라 생성해 놓은 템플릿 선택해서 사용
  * Task
  * Dev Log
  * Error Handling Log
  * KPT