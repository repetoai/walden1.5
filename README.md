# 월든 사이트

《나는 왜 무료했을까 — 숲의 절반, 월든의 하루》와 월든, APT Pub을 소개하는 사이트입니다.
따로 빌드할 것 없이 폴더 그대로 올리면 되는 정적 사이트입니다.

## 폴더 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 사이트 전체 (월든 / 읽기 / 체험 / APT Pub / 책 읽은 분 전용) |
| `img/` | 사진. `img/b/`는 장면 배경용 흐린 사진, `og-*.jpg`는 링크 미리보기 사진 |
| `apt/index.html` | APT Pub 입구. 링크 미리보기에 APT Pub 제목·사진이 뜨고, 열면 APT Pub 탭으로 이동 |
| `reader/index.html` | 책 읽은 분 입구(QR용). 열면 1박 예약·오시는 길 페이지로 이동 |
| `favicon.svg` | 브라우저 탭 아이콘 |
| `vercel.json` | Vercel 설정 (주소 끝 정리, 사진 캐시) |
| `.nojekyll` | GitHub Pages 설정 (그대로 두면 됩니다) |

## 보내는 링크

배포 주소가 `https://주소` 라면:

- 월든: `https://주소/`
- APT Pub: `https://주소/apt/`
- 책 QR: `https://주소/reader/`

## Vercel에 올리기

1. vercel.com 에 로그인 → **Add New… → Project**
2. GitHub 저장소로 올렸다면 그 저장소를 고르고 **Deploy**.
   저장소 없이 올리려면 Vercel CLI에서 이 폴더 안에서 `npx vercel --prod` 를 실행합니다.
3. Framework Preset은 **Other**, Build Command와 Output Directory는 비워 둡니다.
4. 전용 주소(예: metawalden.co.kr)를 쓰려면 프로젝트 **Settings → Domains** 에서 추가합니다.

## GitHub Pages에 올리기

1. GitHub에서 새 저장소를 만들고, 이 폴더 안의 파일을 모두 올립니다(`.nojekyll` 포함).
   웹에서는 **Add file → Upload files** 로 끌어 넣으면 됩니다.
2. 저장소 **Settings → Pages** 에서 Source를 **Deploy from a branch**, Branch를 `main` / `/(root)` 로 저장합니다.
3. 1~2분 뒤 `https://계정이름.github.io/저장소이름/` 에서 열립니다.

## 배포 뒤 한 번 할 일: 링크 미리보기 사진

카카오톡·페이스북 미리보기 사진은 전체 주소가 있어야 확실히 뜹니다. 주소가 정해지면 아래 세 파일에서
`og:image` 줄의 사진 경로 앞에 배포 주소를 붙여 주세요.

- `index.html` : `img/og-walden.jpg` → `https://주소/img/og-walden.jpg`
- `apt/index.html` : `../img/og-apt.jpg` → `https://주소/img/og-apt.jpg`
- `reader/index.html` : `../img/og-reader.jpg` → `https://주소/img/og-reader.jpg`

카카오톡은 미리보기를 한동안 저장해 두므로, 바꾼 뒤에도 예전 미리보기가 보이면
카카오 개발자 사이트의 공유 디버거에서 주소를 넣고 초기화하면 됩니다.

## 아직 채울 것

- 직접 구매 계좌(은행, 계좌번호, 예금주): `index.html` 에서 `확인 중` 으로 검색
- 서점 링크(교보문고, 예스24, 알라딘): 출간 뒤 `btn-off` 버튼을 링크로 교체
