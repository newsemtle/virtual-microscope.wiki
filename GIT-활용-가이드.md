# GIT

..추후 등록 예정..

---

# 협업

## 기본 branch 구조

- `main`
    - 배포 목적의 branch.
    - `dev`에서 배포 준비가 된 코드를 받아옴.
    - merge할 때 version 관리도 함께 진행함.

- `dev`
    - 개발 목적의 branch.
    - feature branch에서 받은 수정사항 통합.
    - 개발이 완료되면 `main`에 merge.

- **feature branch**
    - 특정 기능 개발을 위한 branch를 통칭함. (e.g., `feature/homepage-ui`, `fix/login-bug`)
    - 실제 개발이 이루어지는 장소.
    - 개발이 완료되면 `dev`에 merge.

## Workflow

### 1. 로컬 환경에 저장소 클론

git을 활용해 로컬 디렉토리에 remote repository를 clone 합니다.

### 2. `dev`에서 feature branch 생성

`dev` branch에서 개발하려는 기능을 반영하는 이름으로 feature branch를 생성합니다.  
생성된 branch로 HEAD를 이동시킨 후 개발을 진행합니다.

### 3. 개발 후 `dev`로 merge

개발이 완료되면 `dev`로 pull request를 생성해 merge 요청을 보냅니다.
pull request를 생성할 때는 항상 reviewer를 지정해야 하며 1인 이상의 승인이 있을 시 merge 가능합니다.  
conflict가 발생하면 dev를 자신의 branch로 merge하여 충돌을 해결하거나 reviewer가 github에서 충돌을 해결합니다.

### 4. 배포 준비 되면 `dev`에서 `main`으로 merge

`dev`의 코드가 배포 가능한 시점이 되면, `main` branch에 merge 합니다.  
마찬가지로 pull request를 생성해 요청을 보내야하며 1인 이상의 reviewer가 승인해야 합니다.

## 전략

### branch 활용 (Feature Branch Workflow)

`main` branch로 직접 commit하는 대신, 다음과 같은 방법을 사용함:

- `dev`에서 **feature branch** 생성 (e.g., `feature/homepage-ui`, `fix/login-bug`).
- 해당 branch에서 해당하는 기능 개발 후 변경사항 commit.
- **pull request (PR)** 를 생성해 `dev`에 merge.
- `dev`를 충분히 테스트 해보고, 안정화되면 `dev`를 `main`으로 merge.

### `main`, `dev` branch 보호

- 현재 `main`, `dev`에 **branch 보호 규칙**이 설정되어 있음:
    - pull requests를 통해 commit을 진행해야 함.
    - pull request가 merge 되려면 code review를 해야함. (1인 이상의 reviewer의 승인이 필요.)

### 기타 규칙

- 명확한 commit 메시지 사용 (e.g., `feat: added user authentication`, `fix: resolved login issue`).
- 충돌을 방지하기 위해 공통된 코딩 규칙 사용.
