# 생활 도구 (rndusdn0723.github.io)

생활 계산기 모음 사이트. 정적 HTML/CSS/JS, GitHub Pages, 서버·DB·빌드 없음.

## 도구 추가 규칙

1. `tools/<슬러그>/index.html` 폴더 하나 = 도구 하나. 슬러그는 영문 소문자·하이픈.
2. `tools.json`에 메타(제목·한 줄 설명·갱신일)를 추가한다.
3. `index.html` 목록에 카드를 추가한다(정적 HTML — 검색 크롤러가 읽을 수 있게 JS 렌더링을 쓰지 않는다).
4. `sitemap.xml`에 URL 한 줄 추가.
5. 도구 페이지마다 반드시 넣는다: 사용법 3~5단계 · 계산 방식 · FAQ 3개 이상 · 확인일 · 개인정보(입력값 미전송) 한 줄.

## 공통 규칙

- 절대경로: `/assets/base.css`, `/tools/<슬러그>/`.
- 각 페이지 `<head>`: title · meta description · canonical · OG · JSON-LD(`WebApplication`/`FAQPage`).
- 개인정보(실명·전화·계좌·주소·차량번호) 금지. 이 저장소는 공개다.
- 요금·세율 기본값은 "예시"로 표시하고, 확인일을 적는다.
- 광고는 페이지 20~30개 + 정책 페이지가 갖춰진 뒤에 검토.

## 배포

`main` 브랜치 루트를 GitHub Pages가 그대로 서빙한다. push하면 1분 안에 반영된다.
