# GitHub helloworld 저장소 동기화 방법

로컬 Git 설정과 첫 커밋은 이미 완료되었습니다.

## 1단계: GitHub에서 저장소 만들기

1. https://github.com/new 접속 후 로그인
2. **Repository name**에 `helloworld` 입력
3. **Public** 선택
4. **"Add a README file"** 체크 해제 (이미 로컬에 코드가 있음)
5. **Create repository** 클릭

## 2단계: 원격 연결 후 푸시

아래에서 `YOUR_USERNAME`을 본인 GitHub 사용자명으로 바꾼 뒤, 프로젝트 폴더에서 터미널을 열고 실행하세요.

```powershell
cd "c:\Users\irene\Desktop\Test"
git remote add origin https://github.com/YOUR_USERNAME/helloworld.git
git push -u origin main
```

로그인/비밀번호(또는 토큰) 입력 후 푸시가 완료되면 GitHub과 동기화됩니다.
