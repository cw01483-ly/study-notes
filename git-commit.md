# Git Commit Message Convention  

---

##  1. 기본 구조

\`\`\`
<type>: <간단한 한글 요약>
(공백 한 줄)
<상세 설명 - 선택사항>
\`\`\`

**예시 **

\`\`\`
feat: 회원가입 로직 및 중복검사 기능 추가

- UserService register() 기능 구현
- username, email 중복 검증 로직 추가
- 관련 주석 및 트랜잭션 설정 보완
\`\`\`

---

##  2. Prefix (Type) 규칙표 ★★★

| Type | 의미 | 사용 예시 |
|------|------|-----------|
| **feat** | 새로운 기능 추가 | `feat: 게시글 작성 기능 추가` |
| **fix** | 버그 수정 | `fix: 이메일 중복검사 예외 처리 오류 수정` |
| **refactor** | 코드 리팩토링 (동작 변경 없음) | `refactor: UserService 구조 리팩토링` |
| **style** | 코드 포맷/스타일 수정 (로직 영향 X) | `style: import 정렬 및 공백 정리` |
| **docs** | 문서 수정/추가 (README, 주석 등) | `docs: commit 규칙표 작성` |
| **test** | 테스트 코드 추가/수정 | `test: UserService 단위 테스트 추가` |
| **chore** | 빌드, 패키지, 설정 관련 작업 | `chore: Gradle 버전 업데이트` |
| **perf** | 성능 개선 | `perf: findAllWithPaging 쿼리 최적화` |
| **rename** | 파일/클래스 이름 변경 | `rename: UserDTO → UserResponseDto` |
| **remove** | 불필요한 코드/파일 삭제 | `remove: 사용하지 않는 import 제거` |

---

##  3. 작성 가이드라인

- **제목 줄(요약)**은 50자 이내, 마침표(`.`) 생략  
- **본문(선택)**은 “무엇을 / 왜 / 어떻게” 형식으로 간략히 기술  
- **영문 또는 한글 사용 가능**, 단 한 커밋 내에서는 일관성 유지  
- 커밋 메시지의 첫 글자는 소문자로 시작 (prefix는 소문자 고정)  
- 가능하다면 하나의 커밋에는 **하나의 목적**만 담기  

---

##  4. 예시 모음

\`\`\`
feat: UserService 구현 및 중복검사 로직 추가
fix: 이메일 형식 검증 로직 수정
refactor: PostController 구조 리팩토링
docs: API 명세서 및 주석 업데이트
chore: application.yml 포트 설정 변경
\`\`\`

---

##  5. 참고

- [Conventional Commits 공식 문서](https://www.conventionalcommits.org/)  
