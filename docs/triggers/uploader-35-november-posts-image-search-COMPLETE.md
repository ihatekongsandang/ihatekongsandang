# uploader-35-november-posts-image-search — COMPLETE

**작성일**: 2026-12-02 | **작성 세션**: 반공-업로더 (Opus 5.5)

## 요약
- 대상 26건 모두 guide §4-1 순서(A → B → A-2)로 시도. **이미지 넣음 5건**(B 3 · A-2 2), **비움 21건**(단계별 사유 아래 표).
- 덧붙여 오늘 규칙 적용 대상인 새 게시물 `2026-11-30-instagram-upside-down-taegukgi-meaning`에도 B 1건을 넣고 그 트리거에 `## 이미지 판단` 절을 더함(이 오더 26건 집계와 별도).
- `npm run validate:content` R=0 · 경고 22(작업 전과 같음, 새 경고 0). 본문 수정 없음, `updatedAt`·`translatedAt` 변경 없음. 커밋·빌드 없음.

## 공통 확인
- **B**: 26건의 `sources[]` 언론 기사 85개를 모두 curl로 열어 og:image를 받아 직접 봄(크기는 받은 파일을 `sips`로 잼, 사진 설명은 원문 HTML의 figcaption·og:image:alt). 임시 파일은 저장소 밖 작업 폴더에만 둠.
- **A(공공누리 제1유형 당일 공식 사진)**: 26건 모두 해당 행사 당일 제1유형 사진을 찾지 못함(헌재 선고·법사위 회의·정당 행사·법정 장면은 기관 누리집에 제1유형 당일 사진 없음, korea.kr 사진은 "텍스트에 한하여"라 불가) → 전부 A 불가.
- **A-2**: 기관·장소가 게시물의 대상과 같고 guide A-2 확대 6·13·15줄을 통과할 때만. 정당·인물 발언, 집회, 여론조사, SNS·유튜브 주장 게시물은 15줄 제외 대상으로 중단.

## 26건 표

| # | id | 결과 | 사용 사진(원 페이지) | 단계별 판단 |
|---|---|---|---|---|
| 1 | 2026-11-01-eodguri-war-term-extension-claim | 비움 | — | A 불가 · B 언론 출처 0건(출처 2건 모두 기타) · A-2 유튜브 출연자 주장 게시물(15줄 제외) |
| 2 | 2026-11-01-pochack-household-register-100-chinese-claim | 비움 | — | A 불가 · B 세계일보 og(행정안전부 청사 간판, "행정안전부 제공") 촬영 시점 표기 없음 → 4a 불가 · A-2 SNS 의혹 정리 게시물이고 제목·요약에 기관 이름 없음(15줄 불충족) |
| 3 | 2026-11-03-happenbosu-lee-kimilsung-remark-2024 | 비움 | — | A 불가 · B 뉴데일리(뉴데일리 워터마크, 사진 설명 없음)·뉴시스(2024-01-19 최고위원회의, 같은 행사지만 NEWSIS 워터마크) 불가 · A-2 정당·인물 발언(15줄 제외) |
| 4 | 2026-11-03-wikipost-marine-officer-kimjongun-photo | 비움 | — | A 불가 · B 데일리안 og는 SNS 게시 사진 캡처(모자이크 처리된 장병) → 불가 · A-2 제목이 해병대를 발표 주체로 적음(15줄 "기관이 발표 주체처럼 읽히는 제목" 제외) |
| 5 | 2026-11-08-politicscrush-daejinyeon-kimjongun-welcome-2019 | 비움 | — | A 불가 · B 조선일보 2건(일반 참가자 정면 얼굴 크게, 사진 설명 없음)·데일리안(2019 기자회견, 참가자가 화면 중심 → 원경 ② 불충족, 사진 설명 없음) 불가 · A-2 민간 단체 의혹(6줄 외관도 불가) |
| 6 | 2026-11-08-tessa-gop-fence-animal-judgment | 비움(기존 판정 유지) | — | 리뷰 판정(지점 게시물) 유지. B 뉴시스(다른 날 기자회견)·국제뉴스(300px)·한국경제(철책 위 새 떼 — 제목의 '동물' 비유와 결합, 11줄 불가)·경향(로고) 불가. 새 후보 없음 |
| 7 | 2026-11-10-attendkdz-police-university-abolition-review | 비움 | — | A 불가 · B 시사저널(300px)·뉴데일리(경찰 휘장 근접, 뉴데일리 워터마크) 불가 · A-2 경찰대학 건물 허용 라이선스 사진 검색(위키미디어 공용 "Korean National Police University"·"경찰대학") 결과 상징·인물 사진뿐 |
| 8 | 2026-11-14-focusonemag-opcon-usfk-csis | 비움 | — | A 불가 · B 파이낸셜뉴스(CSIS 인물, 촬영 일시 없음)·문화일보(국방부 장관, 촬영 일시 없음) 불가 · A-2 인물 발언 게시물(15줄 제외) |
| 9 | 2026-11-15-3gnrright-nov7-rally-media | 비움 | — | A 불가 · B 6건: 파이낸셜뉴스(11/7 당일이나 사진 설명이 지목한 장동혁·정점식을 군중 속에서 특정할 수 없음(9항), 앞줄 신원 미확인 정면 얼굴 다수가 약 30 px 안팎 / 짧은 변 675 px로 4.5% 경계 근처 → 애매하면 불가)·매일신문(YONHAP 워터마크)·주간경향(사진 설명 없음, 앞줄 인물이 화면 중심)·아이뉴스24(워터마크)·데일리안(앞줄 정면 얼굴 큼, 사진 설명 없음)·파이낸셜뉴스(11/9 다른 일정) 불가 · A-2 집회 게시물(제외) |
| 10 | 2026-11-16-instagram-martial-law-commanders-testimony | **A-2** | 서울연구데이터서비스 node/60733 법조단지(2020/06, 세부대상지 서울고등법원·서울중앙지방법원) | A 불가 · B 10건: 헤럴드(로고)·뉴시스 2건(2025-09-26·2025-11-24 법정 영상 캡처 — 릴스 장면 시기와 다른 일정)·서울경제(4인 합성)·경향(법정 인물, 사진 설명 없음)·채널A(유튜브 썸네일 자막)·이투데이·시사저널(합성·YONHAP 워터마크·300px)·뉴스핌(DB 사진)·디지털타임스(YONHAP 워터마크) 불가 → A-2 법원 사진(13줄: 제목의 1심·항소심 법원이 같은 서울법원종합청사, 재판 진행 중이라 caption에 "재판 결과를 뜻하지 않습니다.") |
| 11 | 2026-11-17-rekor-choigyojin-nk-visits-2025 | 비움 | — | A 불가 · B 서울신문(후보자 시절 인물, 촬영 일시 없음)·세계일보(인사청문회 — 후보자 자격 일정, §3.1-1 얼굴 불가)·뉴데일리(2025-09-12 첫 출근 — 다른 일정, YONHAP 워터마크) 불가 · A-2 인물 이력 게시물(15줄 제외) |
| 12 | 2026-11-18-instagram-cho-kuk-japan-entry-nsl-record | 비움 | — | A 불가 · B 연합뉴스(og 로고)·주간경향(사진 설명 없음)·YTN(방송 화면)·서울신문(2019 다른 일정) 불가 · A-2 인물 사안(15줄 제외) |
| 13 | 2026-11-20-bridgeissue-martial-law-poll-645 | 비움 | — | A 불가 · B 스트레이트뉴스(여론조사 그래픽, 300px)·디지털타임스(1월 법정 사진, 267px) 불가 · A-2 여론조사(15줄 제외) |
| 14 | 2026-11-20-hotnews24-chief-justice-impeachment-taskforce | **A-2** | 서울연구데이터서비스 node/60611 대법원(2020/06, 대상지 대법원) | A 불가 · B 아시아경제(회의 인물, 사진 설명 없음)·파이낸셜뉴스(의원 인물, 촬영 일시 없음)·이투데이(이투데이 워터마크)·한국일보(한국일보 워터마크) 불가 → A-2 대법원 청사(같은 대상 기관, 제목이 사실 전달형 — 6줄 허용, 선례 `2026-09-22-taekyu-chief-justice-refusal`) |
| 15 | 2026-11-20-kimmeengeon-martial-law-not-insurrection | 비움 | — | A 불가 · B 국민일보(의원 인물, 촬영 일시 없음)·이투데이(역 대합실 TV 뉴스 화면, 단정형 자막)·주간경향(워터마크) 불가 · A-2 의원 발언 게시물(15줄 제외) |
| 16 | 2026-11-20-realnewsrn-songdo-chinese-tourists-march | 비움 | — | A 불가 · B 경인방송(300px, 제보 사진)·KNN(유튜브 썸네일) 불가 · A-2 행진 게시물이고 지점(송도 센트럴파크) → 구역 비명시 인천 광역 사진만 가능하나, 3c·15줄 모두 집회·행진 제외에 해당해 중단 |
| 17 | 2026-11-21-drivingolddaddy-suneung-china-ai-cheating | 비움 | — | A 불가 · B 연합뉴스(og 로고)·위키트리(유튜브 캡처·자막)·매일신문(텔레그램 화면 캡처)·주간경향(시험장 책상 위 안경 — 사진 설명·촬영 일시 없음, 4a 판정 불가) 불가 · A-2 SNS 업체 광고·릴스 주장(15줄 제외) |
| 18 | 2026-11-21-facteye-lee-daejangdong-5500-rebuttal | 비움 | — | A 불가 · B 조세일보(YONHAP 워터마크)·JTBC·파이낸셜뉴스(X 게시물 캡처) 불가 · A-2 인물 발언·SNS 글(15줄 제외) |
| 19 | 2026-11-21-instagram-nsl-repeal-bill-petition | **B** | 시대 2026-11-24 기사 og:image(크레딧 뉴시스) | A 불가 · B 인사이트(청원 화면 캡처)·뉴데일리(의안 화면 캡처)·문화일보(법사위, 촬영 일시 없음) 불가 → 시대 사진: 사진 설명 "서영교 국회 법제사법위원장이 지난 18일 … 법제사법위원회 전체회의에서 의사봉을 두드리고 있다. 더불어민주당 등 범여권은 당일 국가보안법 폐지법률안을 상정했다./뉴시스" — 제목의 11/18 상정과 같은 회의. (가) 위원장(국회의원). (다) 뒤쪽 직원·참석자·취재진 10명 이상, 가장 큰 정면 얼굴 약 46 px / 짧은 변 1067 px = 4.3%(왼쪽 뒤 좌석, 1회 측정 4.5% 미만), 화면 중심 아님, 사진 설명 개별 언급 없음 → 원경 허용. 워터마크·사용 제한 표기 없음(일반 고지만). 1600×1067 |
| 20 | 2026-11-22-ansanheart-kimminseok-jbnu-student-question | 비움 | — | A 불가 · B 오마이뉴스(인물 강연, 사진 설명 없음)·전북일보(AMP 페이지에 og:image 없음, 본문 사진 512px·워터마크 로고) 불가 · A-2 장소는 전북일보 사진 설명의 'JBNU컨벤션센터'로 확인되나 그 건물의 허용 라이선스 사진 없음(위키미디어 공용 검색 결과는 캠퍼스 다른 건물·정문뿐) |
| 21 | 2026-11-23-elegantkorea-hongikpyo-unification-nominee | 비움 | — | A 불가 · B 한국일보(청와대 브리핑 인물, 워터마크)·오마이뉴스(후보자 사진 합성, 258px) 불가 · A-2 인사·인물 게시물(15줄 제외) |
| 22 | 2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024 | **B** | 서울신문 2024-02-19 기사 og:image(크레딧 뉴스1) | A 불가 · B 서울신문 사진: 사진 설명 "김영주 국회부의장이 19일 오후 서울 여의도 국회 소통관에서 더불어민주당 탈당 기자회견을 마치고 취재진의 질문에 답하고 있다. 2024.2.19 뉴스1" — 제목의 2024-02-19 회견과 같은 일정. (가) 국회부의장(국회의원), 다른 인물 없음. 워터마크 없음, 일반 고지만. 2659×3185. 나머지 뉴데일리(워터마크)·서울신문 3/4(서울신문 워터마크)·데일리안(3인 합성) 불가 |
| 23 | 2026-11-25-nospin-china-group-visa-free-extension-2027 | 비움 | — | A 불가 · B 여행신문(AI 생성 그래픽)·이데일리(공항 일반인 정면 얼굴)·JIBS(og 없음)·뉴시스(2025 경복궁 인파, 다른 일정) 불가 · A-2 제목에 담당 기관 이름 없음, 주 담당 기관 1곳을 본문이 특정하지 않음(15줄 불충족) |
| 24 | 2026-11-25-threads-ahncheolsoo-kanggeumsil-china-spy-remark | 비움 | — | A 불가 · B 파이낸셜뉴스(의원 인물, 촬영 일시 없음)·한국경제(페이스북 사진)·주간경향(페이스북 캡처)·머니투데이(10/22 국감 — 다른 일정, 뉴스1 AI학습 금지 표기) 불가 · A-2 인물 발언(15줄 제외) |
| 25 | 2026-11-25-wikipost-china-multiple-visa-100-million-claim | 비움 | — | A 불가 · B SBS Biz·JIBS(og 없음)·뉴시스 2건(공항·경복궁 일반인 정면 얼굴, 다른 일정)·헤럴드(로고) 불가 · A-2 SNS 주장 게시물, 담당 기관 1곳 특정 안 됨(15줄 불충족) |
| 26 | 2026-11-27-pointofissue-foreigner-political-activity-unconformity | **B** | 법률신문 2026-11-26 기사 og:image(크레딧 연합뉴스) | A 불가 · B 법률신문 사진: 사진 설명 "김상환 헌법재판소장과 헌법재판관들이 2026년 11월 26일 서울 재동 헌법재판소 심판정에서 열린 위헌제청·헌법소원 선고를 위해 자리하고 있다. 연합뉴스" — 제목의 11/26 결정과 같은 선고 기일. (가) 헌재소장·재판관(공인). (다) 앞줄 심판정 직원 3명은 모두 옆모습(크기 무관 허용). 바닥 안내판 글자는 '심판정 준수사항'(기관 안내문). 워터마크 없음, 일반 고지만. 1800×1200. 뉴스핌(DB, 209px)·시사저널(300px) 불가 |

**성공 5건**(B 3 · A-2 2) / 비움 21건.

## A-2 세부(2건)
- **node/60733 법조단지** → `2026-11-16-instagram-martial-law-commanders-testimony`
  - 라이선스: 원 페이지 본문의 라이선스 배지 링크(`rel=license`) `creativecommons.org/licenses/by/4.0/deed.ko` — CC BY 4.0(리뷰 77이 같은 링크로 확인한 원본).
  - 저작자: 기관(서울특별시). 서울연구원 아카이브가 직접 올린 원본으로 재업로드 아님.
  - 촬영 2020/06, 사람·워터마크 없음. 파일은 기존 게시물의 저장본(900×685, 개인정보성 메타데이터 없음 — Creator는 편집 소프트웨어명만)을 그대로 복사.
  - 대상지 법조단지, 세부대상지 서울고등법원·서울중앙지방법원 → 제목의 1심·항소심 법원과 일치(13줄).
- **node/60611 대법원** → `2026-11-20-hotnews24-chief-justice-impeachment-taskforce`
  - 라이선스: 같은 위치·같은 링크, CC BY 4.0.
  - 저작자: 기관.
  - 촬영 2020/06, 사람·워터마크 없음. 기존 저장본(900×600)을 복사.

## A-2 재사용·인접 5칸 집계
메인 피드 기준(`publishedAt` 내림차순, 같은 날은 `id` 오름차순, 233건)이다.

- **60733**: 사용 2건(위치 18 · 37) → 19칸 떨어짐 ✅
- **60611**: 사용 2건(위치 14 · 170) ✅
- **대상별 쏠림**
  - 서울법원종합청사 A-2 6건: 원본 3장(60732·60733·60734) ≥ max(3, 2) ✅
  - 대법원 A-2 6건: 원본 3장(60607·60608·60611) ≥ 3 ✅
- **연작 인접**: 위치 14 대법원과 18 법조단지는 대상지가 다른 묶음이다(18줄). 5칸 안에 같은 대상지 사진 없음 ✅

## 바뀐 파일
- `content/posts/2026-11-16-instagram-martial-law-commanders-testimony.md` · `content/posts-en/…` 같은 이름
- `content/posts/2026-11-20-hotnews24-chief-justice-impeachment-taskforce.md` · `content/posts-en/…`
- `content/posts/2026-11-21-instagram-nsl-repeal-bill-petition.md` · `content/posts-en/…`
- `content/posts/2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024.md` · `content/posts-en/…`
- `content/posts/2026-11-27-pointofissue-foreigner-political-activity-unconformity.md` · `content/posts-en/…`
- 새 파일: `public/images/2026-11-16-instagram-martial-law-commanders-testimony/thumb.jpg`, `public/images/2026-11-20-hotnews24-chief-justice-impeachment-taskforce/thumb.jpg`
- (별도) `content/posts/2026-11-30-instagram-upside-down-taegukgi-meaning.md` · `content/posts-en/…` · `docs/triggers/poster-2026-11-30-instagram-upside-down-taegukgi-meaning-COMPLETE.md`
- 오더 `instructions/uploader/35-november-posts-image-search.md` → `instructions/uploader/processed/`

## 검증
- `npm run validate:content`: R=0, 경고 22(작업 전 22, 대상 id 경고 0)
- 영어본 imageCaption은 모두 160자 이내(129~142자)로 직접 셌다. 한국어 caption도 160자 이내다.
- 저장소 독립·민감정보 grep(바뀐 파일 전체 + 이 트리거): 0건
