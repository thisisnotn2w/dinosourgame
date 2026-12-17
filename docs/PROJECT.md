# 프로젝트 안내

## 폴더 구조

| 위치 | 내용 |
|---|---|
| `public/index.html` | 게임 전체 코드. 이 폴더만 인터넷에 공개된다 |
| `docs/PRD.MD` | 기획서 |
| `docs/PROJECT.md` | 이 문서 |
| `firebase.json` | Firebase Hosting 설정 |
| `.firebaserc` | 배포할 Firebase 프로젝트 ID (`dinosourgame-f0fa0`) |

## 저장과 배포

- 코드와 문서는 깃허브 저장소에 보관한다.
- 게임은 Firebase Hosting으로 배포한다.
- 서버나 데이터베이스는 쓰지 않는다. 최고 점수는 브라우저에 저장한다.

## 처음 배포하기

1. 컴퓨터에 Node.js를 설치한다.
2. 저장소 폴더에서 아래 명령을 차례로 실행한다.

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

배포할 프로젝트는 `.firebaserc`에 정해 두어 따로 고르지 않아도 된다. 로그인은 이 프로젝트를 만든 구글 계정으로 한다.

배포가 끝나면 게임 주소가 표시된다. 기본 주소는 보통 https://dinosourgame-f0fa0.web.app 이다.

## 자동 배포 (선택)

저장소를 깃허브에 올린 뒤 아래 명령을 실행하면, 코드가 바뀔 때마다 자동으로 배포되도록 설정할 수 있다.

```bash
firebase init hosting:github
```

- 빌드 명령을 실행할지 물으면 "아니오"를 고른다. 이 게임은 빌드가 필요 없다.
- 배포용 비밀 키는 이 명령이 깃허브 Secrets에 저장한다. 키를 코드나 문서에 직접 적지 않는다.

## 코드를 고칠 때

- 난이도 숫자는 `public/index.html`의 `step`과 `spawn` 함수에 있다.
- 규칙이나 숫자를 바꾸면 `docs/PRD.MD`도 함께 고친다.
