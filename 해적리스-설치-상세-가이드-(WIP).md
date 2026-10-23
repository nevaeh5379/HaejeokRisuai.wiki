# 소스코드를 다운 받아 노드 서버 열기
## 요구사항

- [Git](https://git-scm.com)
- [node.js 24 이상](https://nodejs.org/ko)
- [pnpm](https://pnpm.io)
- postgreSQL (권장)
- 여유 메모리 2기가 이상

## 클론하기
```bash
git clone https://github.com/nevaeh5379/HaejeokRisuai.git
```
해적리스 소스코드를 포함된 `HaejeokRisuai` 폴더가 생깁니다.

## 라이브러리 설치하기
작업 폴더가 HaejeokRisuai 폴더 아닐 경우 `cd ./HaejeokRisuai` 와 같은 명령어를 사용하여 HaejeokRisuai 폴더에 이동합니다.

```bash
pnpm install
```
> [!NOTE]
> 보안으로 인해 특정 라이브러리의 실행 스크립트를 허용할 것인지 요구할 경우 아래와 같이 명령어를 사용하여 허용하도록 합니다.
> ```bash
> pnpm approve-builds
> ```


## 빌드하기

```bash
pnpm build
```

프론드엔드 타입스크립트 소스코드를 빌드합니다.

> [!NOTE]
> server/node 에 있는 타입스크립트 소스코드는 빌드하지 않습니다.


## 실행하기

`node server/node/server.ts` 명령어를 실행하여 해적리스 서버를 엽니다.

> [!NOTE]
> 해적리스 서버 기본포트는 `6001` 포트입니다.