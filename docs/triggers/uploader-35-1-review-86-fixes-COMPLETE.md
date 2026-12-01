# uploader-35-1-review-86-fixes — COMPLETE

**작성일**: 2026-12-02 | **작성 세션**: 반공-업로더 (Opus 5.5)
**근거**: `docs/triggers/reviewer-86-uploader-35-image-review-COMPLETE.md`
**범위**: 지시 1·2. 지시 3(P3-1 pointofissue faceNote, P3-3 업로더 35 트리거 사유 정정)은 슈퍼바이저 커밋 알림 뒤에 한다.

## 1. P2-1 ansanheart — B 이미지 추가
- 대상: `2026-11-22-ansanheart-kimminseok-jbnu-student-question`
- 후보 재확인: sources[] 오마이뉴스 팩트체크 기사(`…/OhmyFact/at_pg.aspx?CNTN_CD=A0003200364`)를 다시 열어 확인했다.
  - og:image는 `ojsfile.ohmynews.com/BIG_IMG_FILE/2026/0120/IE003573012_BIG.jpg`, 3000×2110이다.
  - 본문 사진 설명(▲ 표기, figcaption 아님)은 "(전주=연합뉴스) … 김민석 국무총리가 19일 전북 전주시 전북대학교 JBNU컨벤션센터에서 열린 전북JC·전북자치도 초청 K-국정설명회에서 특별강연을 하고 있다. 2026.1.19 ⓒ 연합뉴스"이다.
  - 업로더 35에서 "사진 설명 없음"으로 적은 것은 figcaption만 본 누락이었다.
- 판정
  - 제목의 1/19 전북대 K-국정설명회와 같은 일정이다(4a).
  - 인물은 국무총리 1인이다((가) 고위공직자 공식 일정).
  - 워터마크·사용 제한 표기는 없다(리뷰어 직접 열람).
- 넣은 값
  - `kind: news`. src는 위 og, sourcePageUrl은 sources[] url과 같은 글자다.
  - 크레딧: 연합뉴스 / Yonhap News Agency
  - caption: "2026년 1월 19일 전북대 JBNU컨벤션센터, 김민석 국무총리가 K-국정설명회에서 특별강연을 하는 모습(원 기사 사진 설명 기준)."
  - faceNote: "국무총리 — K-국정설명회 특별강연(공식 일정) — 원 기사 사진 설명"
  - en imageAlt·imageCaption을 넣었다(imageCaption 144자).
- 정책 §3.6 판단: 게시물은 총리가 대학생 질문 속 '노동신문 국비 배포' 주장을 부인한 사안이다.
  - 총리는 의혹·수사·재판의 당사자가 아니므로 §3.6 의혹 문구 대상이 아니다.
  - 그래서 기본 형식(얼굴 있음·의혹 아님)으로 적었다.
- 업로더 35 집계에 반영하면 이미지 6건(B 4·A-2 2), 비움 20건이 된다.

## 2. P2-2·P2-3(+P3-4·P3-5) 태극기 게시물
- 대상: `2026-11-30-instagram-upside-down-taegukgi-meaning` ko·en
- P2-2: "국가적 망신"을 국민의힘 명의로 고쳤다. 최은석 원내수석대변인은 페이스북 별도 비판 글로 분리했다.
- P2-3
  - 본문 단정 "이 보도 내용과 같습니다"를 "같은 사례인지는 확인되지 않았습니다. … 이 보도와 비슷합니다."로 바꿨다.
  - 제목은 "보도된 횡성 도로 사례는 면사무소가 실수라며 바로잡았고 …"로 한정했다. en 제목도 "in a reported case on a Hoengseong road"로 맞췄다.
- P3-4
  - "회담 사진에서는" → "회담에서는 정상 방향으로 보였다"(ko·en)
  - en description을 "A reel hints that …"(147자)로 바꿨다.
- P3-5: 게시물 트리거 `## 이미지 판단` A줄에 확인한 검색어와 결과를 더했다. 공공누리 표시 원 페이지는 찾지 못했다.
- 아직 배포 전이라 updatedAt·translatedAt은 그대로 두었다.

## 바뀐 파일
- `content/posts/2026-11-22-ansanheart-kimminseok-jbnu-student-question.md`
- `content/posts-en/2026-11-22-ansanheart-kimminseok-jbnu-student-question.md`
- `content/posts/2026-11-30-instagram-upside-down-taegukgi-meaning.md`
- `content/posts-en/2026-11-30-instagram-upside-down-taegukgi-meaning.md`
- `docs/triggers/poster-2026-11-30-instagram-upside-down-taegukgi-meaning-COMPLETE.md`
- `docs/triggers/uploader-35-1-review-86-fixes-COMPLETE.md`(이 파일)

## 검증
- `npm run validate:content`: R=0, 경고 22(새 경고 0, 대상 id 경고 0)
- 위 바뀐 파일을 grep했다(pre-commit 패턴·홈 경로·사진 저작자 이름): 0건

## 남은 일(커밋 알림 뒤)
- P3-1 pointofissue faceNote: "심판정 배석 직원 3명(3/4 측면) — (나) 3b 공무 수행 중 배석자"
- P3-3 업로더 35 트리거: 사유 문구 정정(#3·#4·#5·#9·#11·#15·#16·#19·#20·#21)과 ansanheart 행 갱신
