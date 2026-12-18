---
version: 3
name: CYZAR Brochure — Black, White, Spectral Light, Soap Bubble
description: "해운 보안팀에게 CYZAR를 소개하는 한 장짜리 상세페이지. 검은 바다와 흰 종이가 번갈아 나오고, 빛은 가장자리에서만 스펙트럼으로 갈라지며, 비눗방울의 얇은 막 색(자홍·금·초록·청록·파랑)이 유일한 장식이다. 글꼴은 Pretendard 하나."
inherits: "maritime-CTI/DESIGN.md v2 (앱) — 검정 캔버스, 웜 화이트 잉크, 스펙트럼 5색, 위험도 색을 그대로 가져온다. 글꼴만 브로셔에서 Pretendard 하나로 바꾼다."
viewing: "심사위원이 QR로 휴대폰에서 연다(주 화면 390px). 데스크톱에서는 가운데 760px 칼럼."
delivery: "HTML 파일 한 개(index.html). 사진은 data URI, three.js와 Pretendard는 CDN. GitHub Pages(nkia-sjy.github.io/cyzar)."

colors:
  black: "#000000"          # 표지·검은 페이지 바닥
  canvas: "#050608"         # 검은 페이지 기본
  ink: "#f2f0eb"            # 검은 바탕 위 글자 (웜 화이트)
  ink-muted: "#b9bcc3"
  ink-subtle: "#80858f"
  hair: "rgba(255,255,255,0.12)"
  hair-strong: "rgba(255,255,255,0.28)"
  paper: "#f7f7f4"          # 흰 페이지
  paper-ink: "#08090b"
  paper-muted: "#4a4d55"
  paper-subtle: "#6b6e76"
  paper-hair: "rgba(8,9,11,0.12)"
  # 스펙트럼 (앱에서 가져온 부드러운 빛). 라벤더는 면·배경·강조색으로 쓰지 않는다(채움 금지, design-taste 규칙)
  peach: "#ffd2ae"
  rose: "#f2b3d8"
  ice: "#a3e6ff"
  # 비눗방울 막 (얇은 막 간섭색, 채도 높음 — 가장자리 1~2px, 하이라이트에만)
  film-magenta: "#ff5cc8"
  film-gold: "#ffd66b"
  film-green: "#7dffb2"
  film-cyan: "#5ce1ff"
  film-blue: "#6b7bff"
  # 위험도 (데이터 표기 전용, 장식 금지)
  risk-critical: "#ff2d3f"
  risk-high: "#f25c6b"
  risk-medium: "#f5a524"

gradients:
  spectrum: "linear-gradient(100deg, #ffd66b 0%, #ffd2ae 18%, #ff5cc8 42%, #5ce1ff 72%, #7dffb2 100%)"  # 글자·1px 선에만
  bubble-film: "conic-gradient(from 200deg, #5ce1ff, #7dffb2, #ffd66b, #ff5cc8, #6b7bff, #5ce1ff)"
  rule: "1px 스펙트럼 선 — 섹션 머리의 가는 가로선에만"

typography:
  family: "Pretendard Variable, Pretendard, -apple-system, system-ui, sans-serif"   # 모든 글자. 숫자·라벨 포함. 세리프·고정폭 없음
  source: "https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css"
  wordmark:   { size: "clamp(88px, 27vw, 200px)", weight: 800, tracking: "-0.06em", lineHeight: 0.82 }
  display:    { size: "clamp(40px, 11vw, 76px)", weight: 700, tracking: "-0.045em", lineHeight: 1.08 }
  headline:   { size: "clamp(28px, 7.6vw, 44px)", weight: 700, tracking: "-0.04em", lineHeight: 1.2 }
  title:      { size: "20px", weight: 600, tracking: "-0.025em", lineHeight: 1.4 }
  lede:       { size: "17px", weight: 400, tracking: "-0.01em", lineHeight: 1.7 }
  body:       { size: "15px", weight: 400, tracking: "-0.005em", lineHeight: 1.7 }
  small:      { size: "13px", weight: 400, lineHeight: 1.6 }
  number-xl:  { size: "clamp(56px, 17vw, 112px)", weight: 200, tracking: "-0.05em", lineHeight: 0.9, numeric: tabular-nums }
  number-lg:  { size: "clamp(36px, 10vw, 56px)", weight: 300, tracking: "-0.04em", lineHeight: 1, numeric: tabular-nums }
  eyebrow:    { size: "12px", weight: 600, tracking: "0.14em", uppercase: true }   # 섹션 번호 한 줄에만
  rules:
    - "한국어는 word-break: keep-all. 제목은 text-wrap: balance"
    - "굵기 대비로 위계를 만든다: 큰 숫자는 가늘게(200~300), 제목은 굵게(700), 본문은 400"
    - "대문자 영문 라벨은 섹션당 하나(eyebrow)만"

layout:
  section: "섹션마다 화면 하나(min-height 100svh), 배경은 가장자리까지. 제목(h2)이 맨 위, 세로 가운데 정렬 금지"
  wrap: "내용 폭 min(100% - 48px, 1200px), 좌우 같은 선. 데스크톱 12칸, 휴대폰 한 칸"
  section-padding: "데스크톱 위 120 / 아래 96px, 휴대폰 위 96 / 아래 72px"
  rhythm: "검정 → 흰색 → 검정이 번갈아. 같은 배경이 두 번 이어지면 사이에 1px hair 선"
  grid: "한 칼럼 기본. 숫자 묶음만 2칸. 카드 안에 카드 금지"
  radius: "0 (사각) 기본. 비눗방울·원형 미디어만 50%"

components:
  bubble:
    what: "모든 물방울 = 대시보드 가운데 물방울(frontend/src/components/droplet/DropletScene.js)에서 검은 몸통만 뺀 투명한 물방울. 같은 노이즈 표면(0.028), 같은 세 빛(흰 키 · 청록 · 자홍), 같은 안개 사진 반사, 빛 쪽이 밝은 무지갯빛 테"
    hero: "검은 표지 — 몸통 색 0, 반사만 더해(additive) 뒤의 어두운 안개 배경이 비친다"
    white: "흰 화면 — 같은 유리에 투과(transmission)를 켜 종이가 비치고, 테가 색을 띤다. 화면 밖 WebGL 하나로 방울마다 한 번 그려 원형 캔버스로 붙인다"
    fallback: "WebGL 없는 기기만 CSS 방울(연한 막 색 테 + 창 반사)"
    motion: "움직이지 않는다 — 한 번 그린 정지 화면 (PM 2026-12-17)"
  spectral-edge:
    what: "검은 바탕 위 흰 글자/선의 가장자리에서 빛이 스펙트럼으로 갈라짐"
    use: "섹션 머리의 1px 스펙트럼 선, 큰 숫자 하나에만 spectrum 텍스트 채색(페이지당 최대 1회)"
  stat:
    what: "가는 큰 숫자 + 13px 설명. 테두리 없음, 위에 1px 선"
  row:
    what: "번호(가는 숫자) · 제목(600) · 설명(muted). 아래 1px 선"
  alert-sample:
    what: "관제실 알림 예시. 검정 바탕, 1px hair-strong 테두리, 7px 위험도 사각 마커. 둥근 알약 배지 금지"
  bar:
    what: "출처 비율 막대. 높이 8px, 칸 사이 2px, 막 색 순서(film-blue·film-magenta·film-cyan·film-gold)"
  screenshot:
    what: "실제 앱 화면 캡처(게시글 상세 /messages/:id, 관제실 /threat-log와 그 리포트). 내용은 모두 예시 데이터(예시해운 · example-shipping.com · IMO 9000001)이고 뒤표지에 그렇게 밝힌다"
    frame: "1px hair-strong 테두리 + 위쪽 1px 스펙트럼 선. 설명 문구는 달지 않는다"
    markup: "강조는 청록(#5ce1ff) 2px 네모와 3px 밑줄, 같은 색 라벨"
    phone: "가로가 넓은 화면은 휴대폰에서 읽을 수 있는 부분만 잘라 보여 준다(<picture>)"
  logo:
    what: "앱의 자라 마크(frontend/src/assets/logo-mark.png)를 마스크로, 옆 글자 크기(1.3em)와 글자색으로. 표지 머리줄 앞, 뒤표지 Team CYZAR 뒤"
  button:
    what: "필요할 때만. 흰 사각(0 radius) + 검정 글자, 높이 48px"
  only-mark:
    what: "'그 외 12개 기능'은 이름 앞에 아이콘(PM 제공 12종, 흰색). CYZAR에만 있는 6개(다크웹 주소 자동 추적 · 선박 위협 케이스 · 지정학 위협 분석 · 해양 장비·CVE · 선박·조선소 지도 · 해양 보안 사전)는 아이콘만 스펙트럼으로 칠한다(이름은 흰색 700, 제목까지 칠하면 과하다 PM 2026-12-18). 줄은 모두 같은 흰 hair 선. 아래 범례 한 줄 (PM 2026-12-18)"

motion:
  ease: "cubic-bezier(0.22, 1, 0.36, 1)"
  enter: "섹션이 화면에 들어올 때 12px 떠오르며 나타남(0.8s), 한 번만. prefers-reduced-motion이면 없음"
  backgrounds: "정지. 물방울도 움직이지 않는다"

forced-dark:
  rule: "<meta name=color-scheme content=dark> + @media (prefers-color-scheme: dark) 선언을 유지한다. 없으면 삼성 인터넷 다크 모드·크롬 자동 다크가 흰 페이지를 뒤집어 검은 화면에 흰 숫자 물방울이 나온다(갤럭시, 2026-12-18)"
  numbers: "02 수집 결과는 두 달 치(10/16~12/16)를 한 달 평균으로 환산해 보여 준다. 뒤표지 주석에 밝힌다"

accessibility:
  - "본문 대비 4.5:1 이상 (ink-subtle은 13px 이상 보조 정보에만)"
  - "장식 캔버스는 aria-hidden, 차트는 role=img + aria-label로 수치를 말한다"
  - "목차 링크 :focus-visible 1px 잉크 선, 터치 영역 44px 이상"
  - "lang=ko, 브랜드명 translate=no"

dont:
  - "보라-파랑 AI 그라데이션 배경, 떠다니는 블롭, 글래스 카드 겹치기"
  - "알약 태그·가짜 시스템 라벨 남발"
  - "Pretendard 외 글꼴"
  - "움직이는 배경·물방울"
