# Git & Git_Command 

<hr>

## Git&GitHub&GitBash
### Git
  -  형상 관리 도구 중 하나로 분산 버전 관리 시스템!
 
| 항목 | 내용 |
|------|------|
| 정의 | 분산 버전 관리 시스템(DVCS: Distributed Version Control System) |
| 목적 | 파일의 변경 이력 관리 및 협업 지원 |
| 특징 | 로컬 저장소 중심, 오프라인에서도 버전 관리 가능 |
| 만든 사람 | 리누스 토르발스(리눅스 창시자) |

---
### GitHub
  -  git 이라는 시스템을 기반으로 소스코드와 관련 파일을 저장 >> 버전관리, 백업, 협업

| 항목 | 내용 |
|------|------|
| 정의 | Git 저장소를 **온라인(원격)**으로 관리해주는 서비스 |
| 역할 | 협업 환경 제공, PR 리뷰, 백업 |
| 대표 기능 | Pull Request, Issue Tracker, Portfolio Showcase |

> Git이 **책**이라면  
> GitHub는 **책을 보관하고 함께 읽고 수정하는 도서관**!

### GitBash
  - 윈도우에서 Git 명령어를 사용하게 해주는 터미널!
    
| 항목 | 설명 |
|------|------|
| 역할 | 명령어 기반으로 Git 조작 할 수 있는 환경 제공 |
| 포함된 구성 | Git + Bash Shell 제공 |

> Git을 다루는 **터미널 기반의 컨트롤러**!


---

## Git_Command


| 명령어 | 사용 이유 | 예시 |
|--------|-----------|------|
| `git config --global user.name` | 사용자 이름 설정 | `git config --global user.name "exmaple"` |
| `git config --global user.email` | 사용자 이메일 설정 | `git config --global user.email "ex@example.com"` |
| `git status` | 변경된 파일(추적상태) 확인 | `git status` |
| `git diff` | 수정된 코드 확인 | `git diff` |
| `git add` | 변경 파일 스테이징 | `git add .` |
| `git commit` | 변경을 기록(버전 생성) | `git commit -m "메시지"` |
| `git remote -v` | 원격 저장소 확인 | `git remote -v` |
| `git remote add` | 원격 저장소 등록 | `git remote add origin 주소` |
| `git push` | 로컬 커밋 원격 반영 | `git push origin main` |
| `git pull` | 원격 변경 가져와 병합 | `git pull origin main` |
| `git fetch` | 원격 변경 가져오기(병합 X) | `git fetch origin` |
| `git branch` | 브랜치 목록 확인/관리 | `git branch -a` |
| `git checkout` | 브랜치 이동/생성 | `git checkout -b dev` |
| `git merge` | 브랜치 병합 | `git merge feature/login` |
| `git restore` | 로컬 변경 취소 | `git restore test.txt` |
| `git restore --staged` | 스테이징 취소 | `git restore --staged test.txt` |
| `git commit --amend` | 마지막 커밋 수정 | `git commit --amend` |


---
## Git 주요 용어 정리

| 용어 | 의미 / 역할 | 예시 또는 비유 |
|------|------------|----------------|
| 저장소(Repository) | Git이 관리하는 프로젝트 공간 | **책장이자 파일 기록실** |
| 로컬(Local) 저장소 | 내 컴퓨터에 있는 저장소 | 내 방 책장 |
| 원격(Remote) 저장소 | 서버(GitHub 등)에 있는 저장소 | 도서관 책장 |
| Commit | 작업을 기록한 하나의 버전 | 일기 한 줄 저장 |
| Branch | 기능 개발/버그 수정 등 독립 작업 공간 | 나뭇가지처럼 갈라져 개발 |
| Merge | 브랜치를 하나로 합치는 과정 | 갈라진 길을 다시 하나로 |
| Pull | 원격 → 로컬 **가져와 병합** | 도서관 책 수정본을 집 책장에 반영 |
| Fetch | 원격 → 로컬 **가져오기만** | 새 책은 받았지만 아직 안 읽음 |
| Push | 로컬 → 원격 **업로드** | 집에서 작성한 노트를 도서관에 올림 |
| Clone | 원격 저장소 → 내 컴퓨터 복제 | 도서관 책을 집으로 가져오기 |
| Fork | 남의 저장소를 내 저장소에 복제 | 다른 사람 책을 내 서가에 소장 |
| Pull Request(PR) | 내 변경을 원격 저장소에 반영 요청 | “내가 수정한 내용 반영해줘!” |
| Conflict(충돌) | 서로 다른 변경이 겹쳐 해결 필요 | 같은 책 같은 줄에 서로 다른 밑줄 |
| Stage(Staging) | 커밋할 파일을 잠시 모아두는 공간 | 가방에 넣고 결제 대기 |
| .gitignore | Git이 **무시할 파일 목록** | 비밀 파일 숨기기 |
| HEAD | 현재 작업 중인 Commit(브랜치 포인터) | 내가 지금 읽고 있는 책갈피 |
| Upstream | 기준이 되는 원본 저장소 | 선생님 리포지터리 |
| Origin | 내가 **작업**하는 원격 저장소 | 내 GitHub 저장소 |
