# 10분 컷 내신노트 — 공식 쇼룸

고1 2학기 기말고사 4단계 33권(요약집 6 · 기본 50제 15 · 1등급 씹어먹기 6 · 내신 서술형 6)을 모아 둔 공식 쇼룸입니다.
결제와 열람은 포스타입에서 이루어지며, 이 사이트는 상품 안내와 포스타입 링크만 담당합니다.

- 라이브: https://10minnote.github.io/
- 포스타입: https://www.postype.com/@10min-note (시리즈 `고1 2학기 기말고사`, ID 1726395)
- 인스타그램: https://www.instagram.com/scie_ncpage/

## 구조

| 경로 | 설명 |
|---|---|
| `index.html` | 사이트 전체(스타일·스크립트 포함 단일 파일) |
| `covers/*.jpg` | 책 표지 480×600 (4:5), 최종 PDF 1쪽에서 직접 렌더(쪽수 배지 포함) |
| `fonts/noto-*.woff2` | Noto Sans KR 400·500·700·800·900 서브셋 (사용 글자만) |
| `robots.txt`, `sitemap.xml` | 검색 노출용 |

- 배포: 저장소 `main` 브랜치 루트를 GitHub Pages가 그대로 서빙(legacy build). `*.github.io` 저장소라 첫 푸시에서 Pages가 자동 활성화되었습니다.
- 0원 무료 맛보기(`https://www.postype.com/@10min-note/post/23845589`) 배너는 히어로 CTA 아래·책장 상단·헤더 메뉴·FAQ·푸터에 걸려 있고, 주소는 `build_site.py`의 `FREE_URL` 상수 하나로 관리합니다. 무료 글이 바뀌면 이 값만 고쳐 재빌드하면 됩니다.
- 책 카드의 과목·단계 필터는 `index.html` 안의 `data-subject`, `data-stage` 속성과 소량의 자바스크립트로 동작합니다. 카드 HTML은 빌드 시점에 미리 렌더링되어 자바스크립트가 없어도 전체 목록이 보입니다.

## 갱신 방법

책 목록·가격·링크는 워크스페이스의 `work/site-build/books.json`에서 관리하고,
`python3 work/site-build/build_site.py && python3 work/site-build/build_covers.py && python3 work/site-build/build_fonts.py`
순으로 다시 만든 뒤 이 저장소에 커밋·푸시하면 반영됩니다. 새 책이 늘어 글자가 추가되면 `build_fonts.py`가 폰트 서브셋을 다시 만들어 누락을 막습니다.

- 쪽수가 바뀐 책(개정판·시험지판 교체)은 표지 안에 `A4 28P` 같은 쪽수 배지가 찍혀 있어 표지도 같이 갱신해야 합니다.
  `python3 work/site-build/build_covers_pdf.py [slug ...]`가 `downloads/`의 최종 PDF 1쪽을 그대로 다시 그려 넣습니다(인자 없으면 33권 전부).
- `build_site.py`는 빌드 끝에 `books.json`의 `pages`와 `downloads/` 최종 PDF 쪽수를 전수 대조해 `pages check: OK — 33/33 match PDF`를 찍습니다. MISMATCH가 보이면 books.json과 표지를 먼저 맞추세요.
