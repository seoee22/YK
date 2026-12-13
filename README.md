# My Shift 근무표 — 팀 공용 웹페이지

2027년 4조 2교대 근무표(주간·야간·휴무), 법정공휴일, 대전 대덕구 문평동 날씨를 한 화면에서 보는 정적 페이지입니다.
서버가 없어 GitHub Pages에 그대로 올려 쓰며, **조·특근·메모는 각자 폰 브라우저의 localStorage에만** 저장됩니다(서버 전송 없음).

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 앱 전체(HTML·CSS·JS 한 파일) |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-180.png` | 홈 화면 아이콘 |
| `manifest.webmanifest` | 홈 화면 추가(standalone) 설정 |
| `menu-2026-12-14.jpg` | 본우리집밥 주간 메뉴표(2026.12.14~12.20) 이미지 |

## 날씨

Open-Meteo 무료 API(키 없음)를 브라우저에서 직접 호출합니다.

```
https://api.open-meteo.com/v1/forecast?latitude=36.4413&longitude=127.3945
  &daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max
  &timezone=Asia%2FSeoul&forecast_days=10
```

- 10일 예보를 받아 오늘부터 순서대로 표시, 1시간 동안 `localStorage`(`my_shift_weather_v2`)에 캐시합니다.
- API가 실패하거나 오프라인이어도 달력·근무표·공휴일은 정상 표시되고, 날씨 칸만 안내 문구로 바뀝니다.
- 날씨 데이터 출처 표기는 Open-Meteo(CC BY 4.0) — 하단에 링크가 있습니다.

## 식단

- 상단 **🍽️ 식단** 버튼을 누르면 본우리집밥 주간 메뉴표 이미지가 모달로 열립니다(확대·스크롤·닫기).
- 날짜를 고르면 요약 카드 아래에 그날의 자식·간편식·중식·석식·야식이 표시됩니다. 메뉴 데이터는 `index.html`의 `var MENU`에 있고, 현재 2026-12-14~12-20만 들어 있습니다.
- 메뉴표 이미지를 새 주차로 바꿀 때는 같은 파일명으로 갈아놓거나, `menuImg`의 `src`와 `MENU` 데이터를 함께 고칩니다.

## 데이터 저장 키

| 키 | 내용 |
| --- | --- |
| `my_shift_team` | 본인 조(`A`/`B`/`C`/`D`) 또는 `DAY`(평일 주간·주말/공휴일 휴무, 4조 비교 화면으로 열림) |
| `my_shift_ot_YYYY-MM-DD` | 그 날짜의 특근 시간 |
| `my_shift_memo_YYYY-MM-DD` | 그 날짜의 메모 |
| `my_shift_weather_v2` | 날씨 캐시(1시간) |

브라우저 데이터를 지우면 특근·메모도 함께 지워집니다.

## 근무표 수정

`index.html`의 `var SHIFT = {...}`에서 월별 `A`/`B`/`C`/`D` 문자열을 고칩니다. `G`=주간, `Y`=야간, `.`=휴무이며 문자열 길이는 그 달 일수와 같아야 합니다.
공휴일은 `var HOLI = {...}`에 `"YYYY-MM-DD": HD("이름", "짧은이름")`으로 추가합니다.

## 배포

`main` 브랜치 루트를 GitHub Pages로 게시합니다. 수정 후 `git push`하면 1분 안에 반영됩니다.
