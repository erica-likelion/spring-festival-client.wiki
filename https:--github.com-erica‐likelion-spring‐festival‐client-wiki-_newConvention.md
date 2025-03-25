# 📁 프로젝트 디렉토리 구조 및 역할

본 프로젝트에서 지키기로 한 **규칙(Convention)**을 모아 정리한 내용입니다. 

## 작업 순서
```
Github issue 생성(Feature, bug 등) - 해당 Milestone 및 client Project 연결
->
브랜치 생성 - feat/기능-이슈넘버(Jira 연결 optional)
->
작업 및 PR - review and merge
```

## Git
### Pull Request
```
## 🔥 PR 제목  

## 📌 작업 내용  

## ✅ 체크리스트  
- [ ] 코드가 정상적으로 동작하는지 테스트 완료  
- [ ] 필요한 경우 문서를 업데이트했는지 확인  
- [ ] 코드 리뷰어가 이해할 수 있도록 설명을 추가했는지 확인  

## 📸 스크린샷 (선택)  

## 🚀 테스트 방법  

## 💡 추가 논의할 사항  

## 🙏 리뷰어에게 한마디  
```

### Commit
```
feat: 새로운 기능 추가

fix: 버그 수정

docs: 문서 수정

style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우

refactor: 코드 리팩토링

test: 테스트 코드, 리팩토링 테스트 코드 추가

chore: 빌드 업무 수정, 패키지 매니저 수정, production code와 무관한 부분들

comment: 주석 추가 및 변경

remove: 파일, 폴더 삭제

rename: 파일, 폴더명 수정
```

### issue
```
✨ Feature
📄 설명(자세히 적을수록 좋습니다!)
새로운 기능에 대한 설명을 작성해 주세요.)

✅ 작업할 내용(최대한 세분화 해서 적어주세요!)
할 일을 체크박스 형태로 작성해주세요.

🙋🏻 참고 자료(참고 자료가 있다면 작성해 주세요.)
```

```
🐞 Bug
📄 설명(자세히 적을수록 좋습니다!)
새로운 문제에 대한 설명을 작성해 주세요.

✅ 문제 내용(최대한 세분화 해서 적어주세요!)
문제 유형을 체크박스 형태로 작성해주세요.

🙋🏻 공유 사항(팀원과 공유할 내용이 있다면 작성해 주세요.)
```

### Milestones
```
☑️ 프로젝트 초기세팅
기간:
 
☑️ Page UI
기간

☑️ 기능 구현/상태 관리, API 테스팅
기간

☑️ 테스트 및 QA
기간

☑️ 배포 및 운영 환경
기간

☑️ 운영 및 유지보수
기간
```

## 주석 - JSDOC
### 🌟팀 컨벤션
- 매 함수마다 @param / @returns는 필수로 작성
- 비동기 함수는 @async와 @throws 작성

### ✅ 기본 형식
```
/**
 * 함수 설명 (무엇을 하는 함수인지 명확하게)
 *
 * @param {타입} paramName - 설명
 * @returns {타입} 설명
 */
```
### 📌 주요 태그 정리
|태그 | 설명 | 예시|
|-- | -- | --|
|@param | 함수 인자 설명 | @param {string} name - 사용자 이름|
|@returns / @return | 반환값 설명 | @returns {number} - 계산된 결과|
|@typedef | 커스텀 타입 정의 | @typedef {Object} User|
|@property | 타입 내 속성 설명 | @property {string} name|
|@example | 사용 예시 | @example \n getUser('kim')|
|@deprecated | 사용 중단 경고 | @deprecated 이 함수는 v2부터 제거 예정|
|@async | 비동기 함수임을 명시 | @async|
|@throws | 예외 발생 설명 | @throws {Error} - 요청 실패 시|

