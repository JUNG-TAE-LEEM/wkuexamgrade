# 배포 가이드 — GitHub로 공유하고 자동 업데이트하기

이 플러그인을 GitHub(`https://github.com/JUNG-TAE-LEEM/wkuexamgrade`)에 올려두면, 다른 교수자가 같은 플러그인을 한 줄 명령으로 설치할 수 있고, 본인이 업데이트할 때마다 사용자들이 최신 버전을 받게 할 수 있습니다.

## 1회만 하면 되는 초기 세팅

### 1.1 GitHub 저장소가 비어 있는 경우 (처음 만들었을 때)

PowerShell 또는 cmd에서 플러그인 폴더로 이동:

```powershell
cd "C:\Users\user\Dropbox\# 내가 쓴 논문 & 강의 & 케이스 & 컨퍼런스\강의\00_원광대학교 강의\00 클로드_시험문제출제\중간기말고사시험지변환\wapl-grading-plugin"
```

Git 초기화 + 원격 저장소 연결 + 첫 푸시:

```powershell
git init
git add .
git commit -m "Initial commit: wapl-grading plugin v0.1.0"
git branch -M main
git remote add origin https://github.com/JUNG-TAE-LEEM/wkuexamgrade.git
git push -u origin main
```

> 첫 푸시 시 GitHub 인증 창이 뜨면 GitHub 아이디/비밀번호 또는 Personal Access Token(PAT)으로 로그인합니다. 한 번 로그인해 두면 다음부터는 자동으로 인증됩니다.

### 1.2 GitHub 저장소에 이미 README가 있는 경우

```powershell
cd "C:\Users\user\Dropbox\...\중간기말고사시험지변환\wapl-grading-plugin"
git init
git remote add origin https://github.com/JUNG-TAE-LEEM/wkuexamgrade.git
git pull origin main --allow-unrelated-histories
git add .
git commit -m "Add wapl-grading plugin"
git push -u origin main
```

병합 충돌(conflict)이 나면 GitHub의 README와 로컬 README를 합쳐 저장한 뒤 다시 commit·push.

## 업데이트할 때마다 — 자동 반영시키는 방법

플러그인을 수정한 뒤 "GitHub에 자동 반영"을 가장 단순하게 하는 방법은 **수정 → commit → push** 3단계입니다. 진짜 자동(파일 저장 시 즉시 push)으로 만들려면 추가 도구가 필요한데, 보통은 수동 push가 충분합니다.

### A. 수동 push (권장 — 가장 단순하고 안전)

수정이 끝났을 때:

```powershell
cd "C:\Users\user\Dropbox\...\중간기말고사시험지변환\wapl-grading-plugin"
git add .
git commit -m "Update SKILL.md: 채점 기준 보강"
git push
```

5초면 끝납니다. "버전을 올려서 사용자에게 알리고 싶다" 싶을 때만 push하는 게 추적도 쉽고 안전합니다.

### B. 정말 자동 (저장 즉시 push) — VS Code Auto-Commit 확장

VS Code에서 작업한다면 [GitDoc](https://marketplace.visualstudio.com/items?itemName=vsls-contrib.gitdoc) 확장을 설치하면 파일 저장 후 일정 시간이 지나면 자동으로 commit+push 합니다. 다만 의도치 않은 커밋이 누적되니 권장하진 않습니다.

### C. 버전 번호 올리기

큰 변화가 있을 때는 `.claude-plugin/plugin.json`의 `version` 필드를 올립니다 (semver):

- 버그 수정: `0.1.0` → `0.1.1`
- 새 기능 추가 (호환됨): `0.1.0` → `0.2.0`
- 큰 리팩터·기존 동작 변경: `0.1.0` → `1.0.0`

GitHub의 Releases 기능으로 버전마다 .plugin 파일을 첨부 배포하면, 사용자들이 특정 버전을 명시적으로 골라 설치할 수도 있습니다.

## 다른 사람에게 공유 — 설치 방법 3가지

다른 교수자에게 이 GitHub 링크 하나(`https://github.com/JUNG-TAE-LEEM/wkuexamgrade`)만 알려주면 다음 중 편한 방법으로 설치할 수 있습니다.

### 방법 1: Cowork에서 GitHub URL로 직접 설치 (권장)

Cowork의 플러그인 설치 UI에 GitHub 저장소 URL(`JUNG-TAE-LEEM/wkuexamgrade`)을 넣으면 자동으로 받아서 설치됩니다. 본인이 GitHub에 push할 때마다 사용자도 "업데이트 확인" 버튼으로 최신 버전을 받습니다.

### 방법 2: .plugin 파일 다운로드

GitHub Releases 페이지에서 `wapl-grading.plugin` 파일을 다운로드한 뒤 Cowork에 끌어다 놓으면 됩니다. 인터넷 환경이 제한된 학내 PC에서 유용합니다.

### 방법 3: Git clone (개발자용)

```bash
git clone https://github.com/JUNG-TAE-LEEM/wkuexamgrade.git
```

받은 폴더를 Cowork 플러그인 디렉터리에 복사해 사용. 직접 수정·기여하고 싶은 사람용.

## GitHub Releases로 .plugin 파일 첨부하기 (권장)

매 버전마다 .plugin 파일을 첨부해 두면 방법 2를 쓰는 사용자도 편합니다.

1. GitHub 저장소 → Releases → "Draft a new release"
2. Tag: `v0.1.0` (plugin.json 버전과 일치)
3. Title: `v0.1.0 — initial release`
4. 본문: 변경 내역 간단히 (예: "초기 릴리스. 채점 + 쪽지 발송 자동화")
5. **Attach binaries**: `wapl-grading.plugin` 파일 업로드 (`local_<sessionid>\outputs\wapl-grading.plugin`에 만들어 둔 파일)
6. Publish release

이후 매 버전: `version` 필드 올리고 → push → Release 생성 → .plugin 첨부.

## 자주 하는 실수

- **`.git` 폴더가 압축에 포함되어 .plugin 파일 사이즈가 커짐**: 패키징 시 `-x ".git/*"` 옵션을 빠뜨리면 git 메타데이터가 같이 묶입니다. 본 플러그인 패키징 명령에는 이미 포함되어 있습니다.
- **개인정보 commit**: 학생 이름·학번이 들어 있는 핸드오프 JSON(`*.grading.json`)을 실수로 commit하면 GitHub에 영구 공개됩니다. `.gitignore`로 차단해 두세요 (이 폴더에 이미 있음).
- **Personal Access Token 만료**: GitHub PAT는 만료일이 있으니 push가 갑자기 안 되면 토큰 재발급.
- **버전 번호 안 올리고 push**: 사용자 입장에서 "업데이트 받았는데 뭐가 바뀐 건지 모름". 의미 있는 변경은 `version` 필드를 올려서 알려줍니다.

## 파일 위치 정리

- 플러그인 폴더: `C:\Users\user\Dropbox\...\중간기말고사시험지변환\wapl-grading-plugin\`
- 패키징된 .plugin 파일: 작업 outputs 폴더의 `wapl-grading.plugin` (다운로드 가능)
- GitHub 저장소: `https://github.com/JUNG-TAE-LEEM/wkuexamgrade`
