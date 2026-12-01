# 리뷰 86 — 업로더 35(11월 게시물 이미지) + 새 게시물 태극기 1건 검토 — 완료 트리거

- 담당: 반공-리뷰어 (claude-opus-5-5) · 2026-12-02
- 오더: `instructions/reviewer/processed/86-uploader-35-image-review.md`
- 근거: `docs/triggers/uploader-35-november-posts-image-search-COMPLETE.md`, `docs/triggers/poster-2026-11-30-instagram-upside-down-taegukgi-meaning-COMPLETE.md`
- 기준: guide §4-1(첫 줄 "이미지 찾기 필수" 포함), 정책 §3·§4.5, PRD §6③
- 수행 범위: 읽기·curl·이미지 직접 열람·`npm run validate:content`. 파일 수정·git 쓰기·빌드 없음.
- 점검 방식
  - 이미지 5건과 놓친 후보 3건은 리뷰어가 원본을 받아 Read로 직접 봤다.
  - 비움 21건의 `sources[]` 언론 출처 59건(0건 게시물 1개 포함)은 하위 점검 2개가 **전수** 열었다. og:image를 모두 받아 크기를 재고 직접 봤다.
  - 새 게시물 사실 대조는 하위 점검 1개가 했다.
  - P2 판정 근거는 리뷰어가 원문을 다시 열어 확인했다.

## 판정
🟡 **부분 통과**

- **이미지 5건**: 모두 통과한다. faceNote 문구 P3 1건.
- **비움 21건**:
  - 20건은 비운 결론이 맞다(일부 사유 문구는 부정확).
  - **1건(ansanheart)은 놓친 B 후보가 있어 P2.**
- **새 게시물 태극기**: P2 2건이 있다. 고친 뒤 커밋한다.

---

## 1. 이미지 추가 5건

| id | 종류 | 확인 | 판정 |
|---|---|---|---|
| 2026-11-21-instagram-nsl-repeal-bill-petition | B (시대 2026-11-24, 크레딧 뉴시스) | 아래 1번 | ✅ |
| 2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024 | B (서울신문 2024-02-19, 크레딧 뉴스1) | 아래 2번 | ✅ |
| 2026-11-27-pointofissue-foreigner-political-activity-unconformity | B (법률신문 2026-11-26, 크레딧 연합뉴스) | 아래 3번 | ✅ (faceNote P3) |
| 2026-11-16-instagram-martial-law-commanders-testimony | A-2 (서울연구데이터서비스 node/60733) | 아래 4번 | ✅ |
| 2026-11-20-hotnews24-chief-justice-impeachment-taskforce | A-2 (node/60611) | 아래 4번 | ✅ |

1. **nsl-repeal (시대)**
   - og:image 200, 1600×1067. src와 sourcePageUrl·sources[] url이 일치한다.
   - 사진 설명 원문: "서영교 국회 법제사법위원장이 지난 18일 … 법제사법위원회 전체회의에서 의사봉을 두드리고 있다 … /뉴시스". 제목의 11/18 상정과 같은 회의다(4a).
   - 원본을 다시 쟀다. 왼쪽 뒤 '입법조사관' 명패석 3명 중 가장 큰 얼굴(이마~턱)은 약 42 px / 1067 = **3.9%**다. 업로더 측정값 46 px(4.3%)도 4.5% 미만이다.
   - 이들은 회의에 배석한 직원이라 (나) 3b에도 해당한다.
   - 워터마크 없음. 페이지의 "무단 전재·재배포 금지"는 일반 고지다.
2. **kimyoungjoo (서울신문)**
   - og 200, 2659×3185.
   - 사진 설명 원문 "김영주 국회부의장이 19일 오후 … 국회 소통관에서 더불어민주당 탈당 기자회견을 마치고 … 2024.2.19 뉴스1"이 제목의 일정과 같다.
   - 인물은 국회부의장 1인이다. 워터마크 없음.
   - 페이지 끝의 "무단 전재-재배포, AI 학습 및 활용 금지"는 기사 하단·사이트 푸터의 일반 고지다. 사진 표기가 아니며, 같은 매체 핫링크 선례가 있다.
3. **pointofissue (법률신문)**
   - og 200, 1800×1200.
   - 사진 설명 원문 "김상환 헌법재판소장과 헌법재판관들이 2026년 11월 26일 … 심판정에서 열린 위헌제청·헌법소원 선고를 위해 자리하고 있다. 연합뉴스"가 제목의 11/26 결정과 같은 선고 기일이다.
   - 앞줄 직원 3명은 **3/4 측면**이다. 왼쪽 인물의 얼굴은 약 70 px / 1200 ≈ 5.8%다. 그러나 이들은 재판관(가)의 공식 일정에 배석한 직원이므로 (나) 3b로 허용된다.
   - 다만 faceNote "뒷모습·옆모습·흐림 — 정면 없음"은 사실과 다르다 → **P3-1**.
4. **A-2 2건**
   - **원 페이지 대조**: node/60733과 60611 모두 `rel=license` CC BY 4.0이고, 저작자는 기관이다.
     - 60733: 통합코드 06O02306Dc82000, 2020/06, 대상지 법조단지, 세부대상지에 서울고등법원·서울중앙지방법원.
     - 60611: 06O00706Dc80000, 2020/06, 대상지 대법원.
     - workTitle·workYear·licenseUrl이 원 페이지와 일치한다.
   - **파일**: 기존 저장본과 md5가 같다(60733 = eodguri-kimyonghyun-drone-appeal 저장본, 60611 = firstincome 저장본). 900×685와 900×600이다.
     - EXIF·XMP에 Artist·XPAuthor·GPS·일련번호·소유자·Copyright 필드가 없다. 남은 것은 편집 소프트웨어명과 날짜뿐이다.
   - **이미지 내용**: 직접 봤다. 사람·워터마크 없음.
   - **대상 일치**
     - martial-law: 제목의 1심(서울중앙지법)·항소심(서울고법) 청사와 일치한다(13줄). caption 끝에 "재판 결과를 뜻하지 않습니다."가 있다.
     - hotnews24: 대법원장 탄핵 추진 보도다. 제목이 사실 전달형이라 6줄 허용이고, `2026-09-22-taekyu-chief-justice-refusal` 선례가 있다.
   - **피드 위치를 다시 셌다**(233건, 0부터)
     - 60733: 18·37
     - 60611: 14·170
     - 법조단지 대상 6건의 원본은 3장(60732·60733·60734), 대법원 6건의 원본은 3장(60607·60608·60611)이다. 둘 다 max(3, 2) 이상이다.
     - 14(대법원)와 18(법조단지)은 4칸 떨어져 있지만 대상지가 다른 묶음이다(18줄). 규칙상 허용된다.
     - 다만 같은 기관이 같은 달에 찍은 서초 법원가 사진이라 피드에서 비슷해 보일 수 있다 → 기록만(P3-2).
- **공통 확인**
  - 영어 imageCaption은 83~134자, 한국어 caption은 38~90자다.
  - 세 B 이미지는 각각 사용 1건이다.

## 2. 비움 21건 — 전수 확인

| # | id | 결론 | 리뷰 |
|---|---|---|---|
| 1 | 2026-11-01-eodguri-war-term-extension-claim | 비움 타당 | 언론 출처 0건(기타 2) |
| 2 | 2026-11-01-pochack-household-register-100-chinese-claim | 비움 타당 | 세계일보 860×632 청사 간판, 설명 "행정안전부 제공"뿐이라 시점 미상 |
| 3 | 2026-11-03-happenbosu-lee-kimilsung-remark-2024 | 비움 타당 | 뉴데일리 설명은 "ⓒ뉴데일리DB"라 날짜 없음. 업로더가 적은 "사진 설명 없음"은 엄밀히 틀림. 뉴시스는 워터마크 |
| 4 | 2026-11-03-wikipost-marine-officer-kimjongun-photo | 비움 타당 | 데일리안 600×397. SNS 갈무리이고 400px 미만(사유 1건 누락) |
| 5 | 2026-11-08-politicscrush-daejinyeon-kimjongun-welcome-2019 | 비움 타당 | 데일리안에 사진 설명은 있음(업로더 사유 부정확). 회원 단체가 화면 중심이라 불가. 조선 2건은 315px |
| 6 | 2026-11-08-tessa-gop-fence-animal-judgment | 비움 타당 | 4건 모두 사유 맞음 |
| 7 | 2026-11-10-attendkdz-police-university-abolition-review | 비움 타당 | 시사저널 300×200(9/1 다른 회의). 뉴데일리는 워터마크·DB |
| 8 | 2026-11-14-focusonemag-opcon-usfk-csis | 비움 타당 | FN은 민간 인물 정면·시점 없음. 문화일보는 시점 없음 |
| 9 | 2026-11-15-3gnrright-nov7-rally-media | 비움 **유지 가능** | 아래 2-1 |
| 10 | 2026-11-17-rekor-choigyojin-nk-visits-2025 | 비움 타당 | 후보자 일정·다른 일정·워터마크 |
| 11 | 2026-11-18-instagram-cho-kuk-japan-entry-nsl-record | 비움 타당 | 주간경향에 사진 설명은 있음(11/17 귀국. 업로더 사유 부정확). 개인 출장 귀국 장면이라 공적 활동 아님 |
| 12 | 2026-11-20-bridgeissue-martial-law-poll-645 | 비움 타당 | 그래픽 300×599, 디지털타임스 267px(다른 일정) |
| 13 | 2026-11-20-kimmeengeon-martial-law-not-insurrection | 비움 타당 | 국민일보 348px·시점 없음. 이투데이는 TV 단정형 자막. 주간경향은 다른 일정·워터마크 |
| 14 | 2026-11-20-realnewsrn-songdo-chinese-tourists-march | 비움 타당 | 156px 제보 사진. KNN 썸네일은 자막·로고 |
| 15 | 2026-11-21-drivingolddaddy-suneung-china-ai-cheating | 비움 **유지 가능** | 아래 2-2 |
| 16 | 2026-11-21-facteye-lee-daejangdong-5500-rebuttal | 비움 타당 | 조세일보는 11/12 다른 일정 + 워터마크(사유에 '다른 일정' 추가 권장) |
| 17 | 2026-11-22-ansanheart-kimminseok-jbnu-student-question | **놓친 후보 — P2** | 아래 2-3 |
| 18 | 2026-11-23-elegantkorea-hongikpyo-unification-nominee | 비움 타당 | 한국일보 로고, 오마이뉴스 합성 258px |
| 19 | 2026-11-25-nospin-china-group-visa-free-extension-2027 | 비움 타당 | JIBS 사유 "og 없음"은 틀림. 실제 og는 6/23 다른 일정 사진. A-2 사유 중 "본문이 주 담당 기관 특정 안 함"도 틀림(본문이 법무부를 6회 적음). 결론은 SNS 주장 게시물이라 15줄 제외로 같음 |
| 20 | 2026-11-25-threads-ahncheolsoo-kanggeumsil-china-spy-remark | 비움 타당 | FN은 시점 없음 + YONHAP 워터마크(사유에 추가 권장) |
| 21 | 2026-11-25-wikipost-china-multiple-visa-100-million-claim | 비움 타당 | JIBS "og 없음"은 틀림(다른 일정). 헤럴드 둘째 og(2025-09 수송기, 다른 일정)가 사유 목록에서 빠짐 |

### 2-1. 3gnrright — FN 11/7 집회 사진 (리뷰어 직접 열람)
- og: `image.fnnews.com/…/202611071708593832_e.jpg`, 1200×675, 워터마크 없음.
- 사진 설명은 "장동혁 대표와 정점식 원내대표를 비롯한 참석자들이 7일 … 국민규탄대회에서 구호를 외치고 있다"이다(4a 충족).
- 앞줄 약 20명의 정면 얼굴은 약 24 px / 675 ≈ 3.6%로 5% 미만이다. 그러나 이들이 **화면의 주 피사체**라 원경 조건 ②(초점·화면 중심 아님)를 충족하지 못한다.
- 설명이 지목한 두 사람을 군중 속에서 특정할 수도 없다.
- 업로더의 "애매하면 불가" 판단을 **유지**한다.
- 다만 업로더 사유 중 매일신문은 339px, 주간경향·데일리안은 "사진 설명 없음"이라고 적힌 부분이 틀렸다. 실제로는 설명이 있다(결론은 같음) → P3-3.

### 2-2. drivingolddaddy — 주간경향 수능 책상 사진 (리뷰어 직접 열람)
- og 720×465. 사진 설명은 "…수능이 치러진 19일 서울 영등포구 여의도여자고등학교에서 한 수험생의 책상 위에 안경과 전자기기가 놓여 있다. 사진공동취재단"이다.
- 사람 없음, 워터마크 없음, 게시물과 같은 날 같은 시험이다.
- 업로더가 적은 사유 "사진 설명·촬영 일시 없음"은 **틀렸다** → P3-3.
- 그래도 비움 결론은 **유지**한다.
  - 제목이 "'AI 커닝' 장비 … 스마트안경 1건"이라, 실제 수험생 책상 위 안경 사진과 합쳐 읽히면 그 수험생 안경이 부정행위 장비처럼 보일 위험이 있다(제목과 결합 위험, guide §4-1 선례 "제목과 합쳐 읽힐 위험").
  - 사유를 이렇게 고쳐 적는다.

### 2-3. ansanheart — 오마이뉴스 1/19 사진 = 놓친 B 후보 (**P2-1**)
- `sources[]`의 오마이뉴스 팩트체크 기사(`…/OhmyFact/at_pg.aspx?CNTN_CD=A0003200364`)를 열어 확인했다.
  - og:image `ojsfile.ohmynews.com/BIG_IMG_FILE/2026/0120/IE003573012_BIG.jpg`, 200, **3000×2110**.
  - 사진 설명 원문: "(전주=연합뉴스) … = 김민석 국무총리가 19일 전북 전주시 전북대학교 JBNU컨벤션센터에서 열린 전북JC·전북자치도 초청 K-국정설명회에서 특별강연을 하고 있다. 2026.1.19 ⓒ 연합뉴스".
- 제목의 "2026년 1월 19일 전북대 K-국정설명회"와 같은 일정이다(4a).
- 직접 봤다. 인물은 국무총리 1인(고위공직자 공적 활동 → (가) 허용)이고, 워터마크·사용 제한 표기가 없다.
- 업로더 사유 "오마이뉴스(인물 강연, 사진 설명 없음)"는 **틀렸다**. "이미지 찾기 필수" 규칙상 이 후보를 써야 한다.
- 수정안: `image.kind: news`로 넣는다.
  - `src` = 위 og
  - `sourcePageUrl` = 오마이뉴스 기사 url(sources[]와 같은 글자)
  - `creditName` 연합뉴스 / `creditNameEn` Yonhap News Agency
  - caption: `2026년 1월 19일 전북대 JBNU컨벤션센터, 김민석 국무총리가 K-국정설명회에서 특별강연을 하는 모습(원 기사 사진 설명 기준).`
  - faceNote: `국무총리 — K-국정설명회 특별강연(공식 일정) — 원 기사 사진 설명`
  - 영어 imageCaption은 160자 이내로 한다.
- 캡션이 정책 §3.6 대상인지는 업로더가 판단해 트리거에 적는다. 게시물은 총리가 허위 주장을 '부인'한 사안이라 총리가 의혹 당사자는 아니다.

---

## 3. 새 게시물 2026-11-30-instagram-upside-down-taegukgi-meaning

- **id 날짜**: shortcode `DgW_BoeBhG7`를 해석하면 2026-11-30 17:33 KST로, id와 같다.
- **id**: 이름형 핸들이 아니라 `instagram`이다(34-1 기준). attribution의 원문 핸들 유지는 34-1 결정과 같다.
- **실명**: 비공인 실명 없음. 면사무소 관계자·기자는 이름 없이 썼다.
  - 실명이 나오는 사람: 김민석(총리·당대표), 이재명(대통령), 최민희(국회의원·최고위원), 최은석(원내수석대변인으로 발언 당사자), 리창(외국 현직), 김일성.
- **이미지 B (한국일보 2026-06-25)**
  - og 1078×732. src·sourcePageUrl이 sources[]와 일치한다.
  - 사진 설명 원문 "23일 중국 베이징 칭화대에서 … 면담하고 있는 김민석 국무총리의 옷깃에 잘못 달린 태극기 배지 … 총리실 제공"이 게시물이 다루는 배지 사례 자체다.
  - 얼굴은 입·턱 일부뿐이고 워터마크 없음. 영어 caption 142자. ✅
- **사실 대조**
  - 맞는 것: 아시아투데이 11/30, 아주경제 8/10, 뉴시스 8/17, 2024년 발언, 북조선임시인민위원회 관련 서술. 영어본도 충실하고, 영어 description은 160자다.

### P2
- **P2-2** `content/posts/2026-11-30-instagram-upside-down-taegukgi-meaning.md:59`, en `:23` — **발언 귀속 오류**
  - 게시물 문장: "국민의힘 최은석 원내수석대변인은 '국가적 망신'이라고 비판함(한국일보)".
  - 한국일보 원문(리뷰어 직접 확인): "국민의힘은 '일반인도 아닌 대한민국 국무총리가 … 태극기를 거꾸로 단 모습이 공개됐다는 것 자체가 국가적 망신'이라며 맹공"(당 명의). 최은석 원내수석대변인의 페이스북 글은 별도 문장이고, 거기에는 이 표현이 없다.
  - 수정안: "국민의힘은 '국가적 망신'이라고 비판했고, 최은석 원내수석대변인은 페이스북에 따로 비판 글을 올린 것으로 보도됨(한국일보)". en도 같이 고친다.
- **P2-3** 같은 파일 `:58` 끝과 `:3` 제목, en 제목·대응 줄 — **같은 사안 단정**
  - 문장: "릴스는 장소를 밝히지 않았지만, 산불조심 깃발과 함께 걸린 모습이 이 보도 내용과 같습니다."
  - 운영자가 단정한 문장이다. 릴스 장면이 횡성 사례인지는 보도로 확인되지 않았다.
  - 수정안: "릴스는 장소를 밝히지 않아 같은 사례인지는 확인되지 않았습니다. 산불조심 깃발과 함께 거꾸로 걸린 모습은 이 보도와 비슷합니다."
  - 제목의 "횡성 도로의 거꾸로 태극기는 면사무소가 실수라며 바로잡았고"는 "보도된 횡성 도로 사례는 …"처럼 보도 사례로 한정한다.

### P3
- **P3-4** `:59`, en `:23` "회담 사진에서는 정상 방향" — 아주경제는 "회담에서는 … 정상적인 방향으로 보였다"고 썼다. "사진"이라는 말을 지운다.
  - en description "ties … to a North Korean symbol"은 ko "암시함"보다 강하다. "hints at a link to"로 바꾼다.
- **P3-5** 트리거 `## 이미지 판단`의 A줄은 총리실 사진의 공공누리 표기 여부를 무엇을 보고 판단했는지(페이지·검색어)를 적지 않았다. 확인한 페이지를 한 줄 더한다.

---

## 4. P3 (그 밖)
- **P3-1** `content/posts/2026-11-27-pointofissue-foreigner-political-activity-unconformity.md` faceNote
  - 지금: "원경 인물 3명(뒷모습·옆모습·흐림 — 정면 없음)".
  - 수정안: "심판정 배석 직원 3명(3/4 측면) — (나) 3b 공무 수행 중 배석자".
- **P3-2** 기록만: 대법원(14)·법조단지(18) A-2가 피드 4칸 간격이다. 규칙상 허용이지만 다음 법원가 A-2를 고를 때 참고한다.
- **P3-3** 업로더 35 트리거 표 사유 정정(결론은 바뀌지 않음)
  - #3 뉴데일리: 설명 있으나 날짜 없음.
  - #4: 397px 추가.
  - #5 데일리안: 설명 있음. 조선은 315px.
  - #9 매일신문은 339px, 주간경향·데일리안은 설명 있음.
  - #11 주간경향: 설명 있음, 개인 출장.
  - #15 주간경향: 설명 있음. 결합 위험으로 불가.
  - #16·#20: 워터마크·다른 일정 추가.
  - #19·#21 JIBS: og 있음(다른 일정). #19 A-2: 본문이 법무부를 적음.
  - #21: 헤럴드 둘째 og 추가.

## 5. validate·grep
- `npm run validate:content`: **R=0**, 경고 22건(업로더 기록과 같음). 새 경고 0, 대상 id 경고 0.
- grep 대상 15개 파일: 게시물 ko·en 12개 + 업로더 35 트리거 + 태극기 트리거 + guide.
- 결과: pre-commit 패턴 0, 옛 id(moved-ids) 0, 홈·임시 절대경로 0, 사진 저작자 이름 0.

---

## 커밋 가능 경로
- 이미지 5건
  - `content/posts/2026-11-21-instagram-nsl-repeal-bill-petition.md`
  - `content/posts-en/2026-11-21-instagram-nsl-repeal-bill-petition.md`
  - `content/posts/2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024.md`
  - `content/posts-en/2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024.md`
  - `content/posts/2026-11-27-pointofissue-foreigner-political-activity-unconformity.md`
  - `content/posts-en/2026-11-27-pointofissue-foreigner-political-activity-unconformity.md`
  - `content/posts/2026-11-16-instagram-martial-law-commanders-testimony.md`
  - `content/posts-en/2026-11-16-instagram-martial-law-commanders-testimony.md`
  - `public/images/2026-11-16-instagram-martial-law-commanders-testimony/thumb.jpg`
  - `content/posts/2026-11-20-hotnews24-chief-justice-impeachment-taskforce.md`
  - `content/posts-en/2026-11-20-hotnews24-chief-justice-impeachment-taskforce.md`
  - `public/images/2026-11-20-hotnews24-chief-justice-impeachment-taskforce/thumb.jpg`
- 기록·지침
  - `docs/triggers/uploader-35-november-posts-image-search-COMPLETE.md`
  - `instructions/uploader/processed/35-november-posts-image-search.md`
  - `docs/poster/guide.md` (§4-1 "이미지 찾기 필수" 줄, §6 트리거 항목 — 슈퍼바이저 변경분)
  - `docs/triggers/reviewer-86-uploader-35-image-review-COMPLETE.md`
  - `instructions/reviewer/processed/86-uploader-35-image-review.md`

## 수정 후 커밋
- `2026-11-22-ansanheart-kimminseok-jbnu-student-question`: P2-1로 이미지 추가 (ko·en, 업로더 35 트리거에 기록 추가)
- `2026-11-30-instagram-upside-down-taegukgi-meaning`: P2-2·P2-3 (ko·en, `docs/triggers/poster-2026-11-30-instagram-upside-down-taegukgi-meaning-COMPLETE.md`)
- 두 건 모두 작은 수정이다. 슈퍼바이저 diff 확인으로 갈음할 수 있다.
