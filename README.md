# 웹서비스설계 13주차 실습 3: Docker 이미지와 컨테이너

Nginx 기본 이미지에 정적 웹페이지(index.html) 한 장을 넣어 Docker 이미지로 만들고, 컨테이너 실행·포트 연결·파일 격리·재시작과 재생성·v1에서 v2로의 변경을 확인한 실습입니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `Dockerfile` | `nginx:1.28-alpine`을 기본 이미지로 쓰고, `index.html`을 Nginx 웹 폴더(`/usr/share/nginx/html/`)에 복사합니다. |
| `.dockerignore` | 빌드할 때 `Dockerfile`과 `index.html`만 이미지 쪽으로 보내고 나머지(README, .git 등)는 제외합니다. |
| `index.html` | 화면에 표시되는 페이지입니다. 현재 제목은 `Release v2 is online.`입니다. |

## 실행 방법 (Windows PowerShell 기준)

Docker Desktop을 실행한 뒤, 이 저장소 폴더에서 PowerShell을 열고 한 줄씩 실행합니다.

```powershell
docker version
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저 주소창에 `http://127.0.0.1:18383` 을 입력하면 `Release v2 is online.` 문구가 보입니다.
`127.0.0.1:18383:80`은 내 컴퓨터의 18383번 포트를 컨테이너 안 Nginx의 80번 포트에 연결한다는 뜻입니다.

v1과 비교하려면 `v1` 태그가 붙은 커밋의 index.html로 잠시 되돌려 빌드합니다.

```powershell
git checkout v1 -- index.html
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
git checkout HEAD -- index.html
```

정리할 때는 아래 명령으로 이 실습에서 만든 컨테이너와 이미지 태그만 지웁니다.

```powershell
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

## v1 → v2 변경 내용

| 버전 | 이미지 태그 | 접속 주소 | `index.html`의 `<h1>` |
|---|---|---|---|
| v1 | `wsd13ko:v1` | http://127.0.0.1:18381 | `Release v1 is online.` |
| v2 | `wsd13ko:v2` | http://127.0.0.1:18383 | `Release v2 is online.` |

`index.html`의 제목 한 줄만 바꾸었고 Dockerfile은 그대로입니다. 파일을 고친 것만으로는 실행 중인 v1 컨테이너가 바뀌지 않았고, `docker build`로 v2 이미지를 새로 만든 뒤 그 이미지로 새 컨테이너를 실행해야 v2 문구가 보였습니다. 변경 내역은 커밋 이력에서도 확인할 수 있습니다.
