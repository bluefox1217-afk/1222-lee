# 깃허브 교육

깃(Git)과 깃허브(GitHub) 사용법을 익히기 위한 저장소입니다.

## 첫 실습 · 브랜치부터 PR까지

`hello-github.md` 파일을 만들고, 내 GitHub 저장소의 `main`에 합쳐 달라는 요청인 **풀 리퀘스트(Pull Request, PR)**를 열어 봅니다.

### 1. 준비하기

1. GitHub에 로그인하고 컴퓨터에 [Git](https://git-scm.com/install)을 설치합니다.
2. Windows에서는 PowerShell이나 Git Bash, macOS에서는 터미널을 엽니다. `git --version`을 입력해 버전이 표시되는지 확인합니다.
3. GitHub에서 이 저장소가 내 계정 소유이면 그대로 사용합니다. 다른 사람의 저장소를 보고 있다면 오른쪽 위 **Fork → Create fork**를 눌러 내 계정에 실습용 복사본을 만듭니다. 이미 같은 저장소의 포크가 있다면 그 포크를 사용합니다.
4. 내 저장소에서 **Code → HTTPS** 주소를 복사합니다. 명령의 예시 주소를 복사한 주소로 바꿉니다. `practice-repo`는 내 컴퓨터에 만들어질 폴더 이름입니다.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git practice-repo
cd practice-repo
git remote -v
```

`origin`의 `push` 주소가 내 계정의 저장소를 가리키는지 확인합니다. [저장소 복제 도움말](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

### 2. 브랜치 만들기

브랜치는 변경을 따로 작업할 공간입니다. `main`에서 `practice/first-pr`를 만들고 그 브랜치로 이동합니다.

```bash
git switch main
git pull --ff-only origin main
git switch -c practice/first-pr
git branch --show-current
```

마지막 명령의 출력은 `practice/first-pr`입니다.

### 3. 파일을 만들고 커밋하기

편집기에서 `practice-repo` 폴더를 열고 `README.md` 옆에 `hello-github.md`를 저장합니다. 아래 두 줄을 파일에 넣습니다.

```markdown
# 첫 GitHub 실습
브랜치를 만들고 첫 커밋을 남겼습니다.
```

터미널에서 `git status --short`를 실행하면 `?? hello-github.md`가 표시됩니다. `??`는 Git이 아직 추적하지 않는 새 파일이라는 뜻입니다.

이 저장소에서 사용할 커밋 이름과 이메일을 설정합니다. 명령 안의 예시 값을 내 정보로 바꿉니다. 공개 저장소에 개인 이메일을 표시하고 싶지 않다면 GitHub **Settings → Emails**에 표시되는 `noreply` 주소를 사용합니다.

```bash
git config user.name "YOUR NAME"
git config user.email "YOUR-COMMIT-EMAIL"
```

`git add`로 다음 커밋에 포함할 파일을 고르고, `git commit`으로 변경을 설명과 함께 내 컴퓨터에 기록합니다.

```bash
git add hello-github.md
git diff --staged
git commit -m "첫 GitHub 실습 파일 추가"
git log -1 --oneline
```

마지막 출력에 커밋 메시지가 보이면 성공입니다.

### 4. GitHub에 푸시하기

`git push`는 내 컴퓨터의 커밋을 GitHub에 올립니다. `-u`를 붙이면 로컬 브랜치와 GitHub의 같은 브랜치가 연결되어 이후에는 `git push`만 실행해도 됩니다.

```bash
git push -u origin practice/first-pr
```

브라우저 로그인 창이 뜨면 실습용 저장소를 소유한 GitHub 계정으로 로그인합니다. 내 저장소 페이지를 새로고침하고 브랜치 메뉴에서 `practice/first-pr`를 선택했을 때 `hello-github.md`가 보이는지 확인합니다. [HTTPS 인증 도움말](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git)

### 5. 풀 리퀘스트 열기

1. **내 GitHub 저장소**에서 **Pull requests → New pull request**를 엽니다.
2. **base**는 변경을 받을 `main`, **compare**는 변경이 들어 있는 `practice/first-pr`로 선택합니다. 저장소 선택 메뉴가 보이면 양쪽 모두 **내 계정의 저장소**인지 확인합니다. 포크에는 원본 저장소가 대상으로 표시될 수 있습니다.
3. 비교 화면에서 `hello-github.md` 한 파일만 추가됐는지 확인하고 **Create pull request**를 누릅니다.
4. 제목은 `첫 GitHub 실습 파일 추가`, 설명은 `브랜치와 PR을 연습하기 위해 hello-github.md를 추가했습니다.`로 작성합니다. **Create pull request**를 한 번 더 눌러 등록합니다.

PR 번호(`#1` 등)가 생기고 **Files changed**에서 추가한 파일을 볼 수 있으면 실습 완료입니다. [풀 리퀘스트 실습 도움말](https://docs.github.com/en/pull-requests/get-started/pull-request-quickstart)

### 막혔을 때

| 보이는 증상 | 확인할 것 |
| --- | --- |
| `not a git repository` | 터미널에서 `cd practice-repo`로 복제한 폴더에 들어갔는지 확인합니다. |
| `pathspec 'hello-github.md' did not match any files` | 파일을 저장했는지, 이름이 `hello-github.md.txt`로 끝나지 않는지 확인합니다. |
| `Permission denied` 또는 `403` | `git remote -v`의 주소가 내 저장소인지, 그 저장소에 쓰기 권한이 있는 계정으로 로그인했는지 확인합니다. |
| PR 화면에서 변경이 없다고 표시됨 | 실습 브랜치를 푸시했는지, **base**가 `main`이고 **compare**가 `practice/first-pr`인지 확인합니다. |
