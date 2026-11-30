# reviewer-83 — 미커밋 게시 산출물 묶음 B(16건) 검토 — COMPLETE

- 담당: 리뷰어 (Opus 5.5) · 실제 모델 ID `claude-opus-5-5` · 2026-11-30 · 하위 에이전트
- 한 일: 검토만 했다. 파일 수정·git 쓰기·빌드는 하지 않았고 `validate:content`만 실행했다.
- 오더: `instructions/reviewer/processed/83-poster-backlog-B-review.md`(이동)
- 기준: `docs/poster/guide.md` 전체, `planning/card-image-policy.md` §3·§4.5, `content/README.md`, PRD §5.4(포털 주소 금지)·§6③(실명 예외 4종·피의자/피고인 이니셜)
- 방법:
  - 16건 ko 본문의 출처 54개 주소를 모두 직접 받아 본문 텍스트로 바꿨다(저장소 밖 scratch).
  - 따옴표 인용과 수치는 스크립트로 출처 텍스트와 1차 자동 대조했고, 불일치한 항목은 모두 원문 문맥을 직접 열어 판정했다.
  - 법령(주민등록법 시행령 제6조의2)은 korean-law 도구로 조문 전문을 확인했다.
  - KNN 유튜브는 oEmbed 제목과 영상 설명·업로드 시각으로 확인했다.
- 이미지: 16건 모두 `image` 블록이 없다(원 SNS 이미지 미사용·대체 카드). 이미지 점검(3)은 해당 없음이다.
- 병합: 이 묶음 16건은 모두 신규(미추적) 게시물이다. 기존 게시물 수정분은 없다. 신규 게시물 안의 병합 갱신 절(`nsl-repeal` ← @hotnews24_today·@wend.mag, `wikipost` ← `nospin` 상호 링크)은 그 게시물 안에서 검토했다.

## 판정 요약: 🔴 **P1 1 · P2 9 · P3 16** — 그대로 커밋 가능 9건, 수정 후 재검토 7건
| # | id | 판정 | 요지 |
|---|---|---|---|
| 1 | `2026-11-21-bridgeissue-martial-law-poll-645` | P3 | 수치 26개 모두 일치. 인용 1곳 문구 변형 |
| 2 | `2026-11-21-facteye-lee-daejangdong-5500-rebuttal` | **P1**·P2 | 피고인 비공인 실명(제목·요약·본문·영어본), 포털 출처 2 |
| 3 | `2026-11-21-hotnews24-chief-justice-impeachment-taskforce` | P2 ×2 | 비공인 정당 직위자 실명(+영어 오역), 포털 출처 2 |
| 4 | `2026-11-21-realnewsrn-songdo-chinese-tourists-march` | P3 | 사실 모두 일치. 영어 description 165자(새 경고 1) |
| 5 | `2026-11-22-drivingolddaddy-suneung-china-ai-cheating` | ✅ | 인용·수치 모두 일치 |
| 6 | `2026-11-22-jinkyeongkim-cho-kuk-japan-entry-nsl-record` | ✅ | 모두 일치(1995-05-12 대법원 94도1813 포함) |
| 7 | `2026-11-22-jinkyeongkim-nsl-repeal-bill-petition` | P2 | 뉴데일리 수치가 출처와 다름 |
| 8 | `2026-11-23-ansanheart-kimminseok-jbnu-student-question` | ✅ | 모두 일치. 일반인 학생 이름·얼굴 미사용 |
| 9 | `2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024` | P2 ×2 | 포털 출처(매체명 누락), "총선 출마" 출처 없음 |
| 10 | `2026-11-24-elegantkorea-hongikpyo-unification-nominee` | ✅ | 모두 일치 |
| 11 | `2026-11-24-pochack-household-register-100-chinese-claim` | ✅ | 시행령 조문과 일치 |
| 12 | `2026-11-24-rekor-choigyojin-nk-visits-2025` | ✅ | 모두 일치 |
| 13 | `2026-11-25-wikipost-china-multiple-visa-100-million-claim` | ✅ | 모두 일치 |
| 14 | `2026-11-26-dexterlee-ahncheolsoo-kanggeumsil-china-spy-remark` | P2 | 출처 1건이 집계 사이트(원 매체 아님) |
| 15 | `2026-11-26-nospin-china-group-visa-free-extension-2027` | P2·P3 | 포털 출처 1, 법무부 인용 문구 변형 |
| 16 | `2026-11-28-pointofissue-foreigner-political-activity-unconformity` | ✅ | 모두 일치 |

- 공통 P3(P3-1): id 날짜가 원문 게시일과 다른 건이 13건이다(아래).

### ✅ 그대로 커밋 가능 (9건)
- 오른쪽 열의 P3는 선택 사항이다.

| id | 남은 P3 |
|---|---|
| `2026-11-21-bridgeissue-martial-law-poll-645` | P3-2 |
| `2026-11-21-realnewsrn-songdo-chinese-tourists-march` | P3-3. 커밋 전에 고치기를 권한다 — 새 경고의 원인이다 |
| `2026-11-22-drivingolddaddy-suneung-china-ai-cheating` | — |
| `2026-11-22-jinkyeongkim-cho-kuk-japan-entry-nsl-record` | — |
| `2026-11-23-ansanheart-kimminseok-jbnu-student-question` | — |
| `2026-11-24-elegantkorea-hongikpyo-unification-nominee` | — |
| `2026-11-24-pochack-household-register-100-chinese-claim` | — |
| `2026-11-24-rekor-choigyojin-nk-visits-2025` | — |
| `2026-11-28-pointofissue-foreigner-political-activity-unconformity` | — |

- `wikipost`(13번)는 판정 ✅이지만, 본문이 `nospin`(15번) id로 링크를 건다. 15번을 고쳐 재검토할 때 같이 커밋하기를 권한다. 그래서 수정 후 재검토 묶음에 함께 넣었다.
- id 날짜(P3-1)를 고치기로 하면 이 9건도 id·파일명·상호 링크가 바뀐다. 그 경우 수정 뒤 validate로 링크만 다시 확인하면 된다.

### 🔧 수정 후 재검토 필요 (7건)
- `2026-11-21-facteye-lee-daejangdong-5500-rebuttal` — P1-1, P2-1
- `2026-11-21-hotnews24-chief-justice-impeachment-taskforce` — P2-2, P2-3
- `2026-11-22-jinkyeongkim-nsl-repeal-bill-petition` — P2-4
- `2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024` — P2-5, P2-6
- `2026-11-26-dexterlee-ahncheolsoo-kanggeumsil-china-spy-remark` — P2-7
- `2026-11-26-nospin-china-group-visa-free-extension-2027` — P2-8
- `2026-11-25-wikipost-china-multiple-visa-100-million-claim` — 15번과의 상호 링크 때문에 함께 커밋 권장(판정 자체는 ✅)

## P 목록
### P1
- **P1-1 피고인인 비공인의 실명** — `facteye`
  - 위치:
    - ko `content/posts/2026-11-21-facteye-lee-daejangdong-5500-rebuttal.md:3`(제목)·`:4`(요약)·`:46`
    - en `content/posts-en/…:3`(제목)·`:22`·`:23`
    - poster 트리거 판단 줄
  - 근거: PRD §6③ "공통 제외" — 그 인물이 피의자·피고인으로 등장하는 형사 절차를 서술하면 그 게시물 안에서는 처음부터 끝까지 이니셜로 쓴다(확정 유죄 보도 시에만 예외).
    - 본문 :47이 이 인물의 기소·1심 징역 6년·항소심 진행(미확정)을 서술한다(조세일보 원문과 일치).
    - 이 인물은 성남도시개발공사 전 팀장·변호사로, 정책 §3.1 공인 범위 밖이다. 본인 공개 발언(인터뷰)이라 실명 예외 ①에 해당하더라도, 형사 절차 서술이 있으면 이니셜이 우선한다.
  - 수정안:
    - ko는 전부 "ㅈ 변호사"(또는 "대장동 사업 실무자였던 변호사")로 바꾼다. 예: 제목 `… — 대장동 실무자 출신 ㅈ 변호사 인터뷰 공유, …`
    - en은 `a lawyer surnamed Jeong`(또는 `lawyer J.`)으로 바꾸고, 괄호 한글 병기를 지운다.
    - poster 트리거의 이름도 지운다(운영 기록 실명 금지).
  - 출처 `name`(기사 제목)에는 이름이 없다. 확인했다.

### P2
- **P2-1 포털 전재 주소 2건** — `facteye` ko `:18`·`:22`(조세일보·JTBC, `m.news.nate.com`)
  - PRD §5.4·§372: `sources[].url`은 원 매체 주소를 쓰고, 찾지 못하면 그 출처를 뺀다.
  - 수정안: 조세일보·JTBC 원 기사 주소로 바꾼다. 못 찾으면 해당 출처를 빼고 본문의 (조세일보·JTBC) 인용을 파이낸셜뉴스 범위로 줄인다.
  - 파이낸셜뉴스에도 X 글 인용과 '대장동 잘된 거 알지만 시킨 건 해야죠' 취지가 있다. 다만 해당 변호사의 1심 형량은 조세일보에만 있다.
- **P2-2 비공인 정당 직위자 실명** — `hotnews24` ko `:48` "{성명} 민주파출소장", en `:20` "lawyer {성명}"(이름은 이 기록에 옮기지 않음)
  - guide §4-1 판단 선례: 정당 직위가 §3.1 공인 범위표 밖이면 비공인이다. 이 인물은 위원 명단에 나올 뿐 본인 발언의 당사자가 아니라 실명 예외 ①에도 해당하지 않는다.
  - en은 원문에 없는 "lawyer" 직함을 붙였다(오역).
  - 수정안: ko `…노종면 의원과 민주파출소장 등이 참여` / en `…Noh Jong-myun, along with the head of the party's "Democracy Police Box" committee`
- **P2-3 포털 전재 주소 2건** — `hotnews24` ko `:15`·`:19`(아시아경제·파이낸셜뉴스, nate)
  - 수정안: 원 매체 주소로 바꾼다. 못 찾으면 출처를 빼고 해당 인용을 이투데이·한국일보 범위로 줄인다.
  - 김민석 대표 발언과 추진단 명단은 nate 두 건에만 있다.
- **P2-4 출처와 다른 수치** — `nsl-repeal` ko `:66`, en `:23`
  - 본문은 "발의 직후 국회 입법예고 게시판에 8만9천여 건의 의견이 달려 대다수가 반대 의견이었다고 보도됨(뉴데일리)"이다.
  - 같은 주소의 뉴데일리 원문은 "입법 예고된 '국가보안법 폐지법률안'에는 하루 만에 1만6000건이 넘는 반대 의견이 달렸다"이고, 기사 제목도 "입법 예고 하루 만에 반대 1만6000여 건"이다. '8만9천'은 원문 어디에도 없다.
  - 수정안: `발의 직후 국회 입법예고 사이트에 하루 만에 1만6천 건이 넘는 반대 의견이 달렸다고 보도됨(뉴데일리).` en `…more than 16,000 opposing comments within a day…`
  - `sources[].name`도 현재 기사 제목("국보법폐지법, 입법 예고 하루 만에 반대 1만6000여 건 … \"국가 흔드는 이적 입법\"")에 맞춘다. 지금은 부제목을 제목처럼 적었다.
- **P2-5 포털 주소·매체명 누락** — `geonwoovibes` ko `:26`(`v.daum.net`)
  - `name`이 "민주당 탈당 김영주, 국민의힘 입당···… (다음 뉴스 게재)"로 매체명이 없다. 원문은 **경향신문**(2024-03-04, 이두리 기자)이다.
  - 수정안: 경향신문 원 기사 주소로 바꾸고, `name: "경향신문 — 민주당 탈당 김영주, 국민의힘 입당···\"최선 다해 승리하겠다\""`로 고친다.
- **P2-6 출처에 없는 서술** — `geonwoovibes` ko `:48` "22대 총선 영등포갑에 국민의힘 후보로 출마한 것으로 보도됨"(en `:22` 같은 문장)
  - 세 출처 모두 "출마 유력"(경향)·"출마 여부 … 생각한 게 없다"(뉴데일리)까지만 적는다. 출마 사실을 적은 출처가 없다.
  - 수정안: `영등포갑 출마가 유력하다고 보도됨(경향신문)`으로 낮추거나, 공천·출마를 적은 원 매체 기사를 `sources[]`에 더한다.
- **P2-7 집계 사이트 주소** — `dexterlee` ko `:30` 머니투데이 "(서플 게재)" `supple.kr`
  - 서플은 기사 집계 서비스이고 원 매체가 아니다(PRD §5.4 취지).
  - 같은 페이지가 원문 링크 `https://www.mt.co.kr/politics/2026/11/25/2026112508355576194`를 담고 있다.
  - 수정안: 그 주소로 바꾸고 `name`의 "(서플 게재)"를 지운다. 내용(윤건영 의원 반박 인용)은 원문 문장과 일치하는 것을 확인했다.
- **P2-8 포털 전재 주소 1건** — `nospin` ko `:19`(이데일리, nate)
  - 수정안: 이데일리 원 기사로 바꾼다. 못 찾으면 출처를 뺀다. 2차 연장 사실은 여행신문만으로도 뒷받침된다.
- **P2-9(집계)** P1-1·P2-1~P2-8을 고친 뒤, 리뷰어가 해당 7건을 재검토한다.

### P3
- **P3-1 id 날짜 ≠ 원문 게시일 (13건)** — guide §4 "id = `{원문 게시일}-{계정 약칭}-{주제}`"
  - 해당 건(원문 게시일 → id 날짜):
    - bridgeissue 11-20→21, hotnews24 11-20→21, realnewsrn 11-20→21
    - drivingolddaddy 11-21→22, cho-kuk **11-18→22**, nsl-repeal 11-21→22
    - ansanheart 11-22→23, elegantkorea 11-23→24, pochack **11-01→24**, rekor **11-17→24**
    - dexterlee 11-25경→26, nospin 11-25→26, pointofissue 11-27→28
  - facteye·geonwoovibes·wikipost는 일치한다.
  - 아직 커밋 전이라 id를 바꿔도 리다이렉트가 필요 없다. 슈퍼바이저가 정하되, 바꾸면 상호 링크도 함께 고친다(cho-kuk ← nsl-repeal, nospin ↔ wikipost, dexterlee ← nsl-repeal).
  - 본문 서두에 원문 날짜가 적혀 있어 독자 오도는 없다. 그래서 P3로 둔다.
- **P3-2** `bridgeissue` ko `:40` 인용 '윤 대통령이 내란을 저질렀다'·"76.0%가 동의"
  - 스트레이트뉴스 원문은 '윤 대통령이 내란죄를 범했다'는 주장에 "공감" 76.0%다. 따옴표 안을 원문대로 고친다(en `:22`도).
- **P3-3** `realnewsrn` en `:4` description 165자 → `validate:content` 새 경고 1건(이 묶음 유일)
  - guide §4-1 "description ≤160자", §5 "해당 id 경고 0".
  - 수정안(149자): `An Instagram reel criticizes a Chinese tour group's Nov. 13 march in Songdo and a tourism subsidy; reports say the red flags were not Chinese national flags.`
- **P3-4** `nospin` ko `:51` 법무부 인용 "상시화 방안 등은 검토한 바 없다"
  - 원문(법무부 알림 2025-07-07)은 "단체관광객 무비자 상시화, 개인관광객 비자 면제 확대하는 방안 및 … 연장 관련도 전혀 검토한 바 없음"이다. 따옴표 안을 원문 구절(`"전혀 검토한 바 없음"`)로 맞춘다.
- **P3-5** `nsl-repeal` ko `:71` 출처 귀속
  - "반국가단체 구성·가입, 잠입·탈출 …" 서술은 문화일보에 있고 시대에는 없다. 문장 끝 출처를 `(문화일보·시대)`로 고친다.
- **P3-6** `geonwoovibes` 제목·요약의 "김영주 의원"
  - 본문은 "당시 국회부의장"으로 적었는데, 제목·요약은 현직처럼 읽힌다. `김영주 당시 국회부의장`으로 맞추기를 권한다(en "Rep." 동일).
  - 또 본문 끝 "회견 원문 문장을 대조하지 못해"와 달리, 뉴데일리 원문에 "저는 친명도 아니고 반명도 아니다"가 있다. 원하면 인용으로 옮길 수 있다.
- **P3-7** `drivingolddaddy`·`cho-kuk` 출처 "연합뉴스(한민족센터 게재)" `koreancenter.or.kr`
  - 페이지 하단 표기상 연합뉴스가 운영하는 매체(발행인·주소 연합뉴스)라 포털 전재는 아니다. 판정에 영향은 없다.
  - 가능하면 `yna.co.kr` 원 기사 주소가 더 정확하다.
- **P3-8** `wikipost` "당초 2026년 6월 30일까지였던 이 제도는 …(JIBS)"
  - 6월 30일 종료 예정은 뉴시스(2025-09-07)에 있고, JIBS는 "이달 말 종료 예정"이다. 출처 괄호를 `(뉴시스·JIBS)`로 바꾼다.
- **P3-9~P3-16(기록 정정, 내용 영향 없음)**
  - poster 트리거 4건(facteye·hotnews24·realnewsrn·geonwoovibes)의 "validate 통과(새 경고 없음)"·"출처" 줄이 실제와 다르다. realnewsrn은 영어 description 경고가 있고, 포털 게재본을 출처로 적었다.
  - 다음 poster 작업부터는 guide §5 명령으로 해당 id 경고까지 확인한다.

## 6. validate
- `npm run validate:content`: **R=0**, 실패 0, 경고 **23건**(검사 464 = ko 232·en 232).
- 23건 중 22건은 커밋된 기존 게시물의 description 길이 경고(직전 리뷰와 같은 목록)다. **새 경고 1건 = `posts-en/2026-11-21-realnewsrn-…` description 165자**(P3-3).
- 이 묶음의 나머지 15건은 경고 0이다. 집계는 `public 1 · open 54 · news 34`다.
  - news 34는 묶음 A 쪽 변경을 포함한 값이다. 이 묶음 16건은 이미지가 없다.

## 7. 저장소 독립·민감정보 grep
- 대상: 16건 ko·en 32파일 + poster 트리거 16 + `poster-hold-*` 40 + `poster-merge-*` 16 = **104파일**(hold 40·merge 16 개수 확인).
- 패턴: pre-commit 훅 패턴(다른 서비스명·계정·홈 경로)에 홈·임시 절대경로 접두와 개인 메일 도메인을 더했다 → **0건**.
- 옛 id: `content/retired-ids.txt` 12개 → 104파일 **0건**.
- 내부 링크 `/post/{id}`: 모두 실제 파일이 있다. 깨진 링크 0이다.
- 사진 저작자 이름: 이 묶음은 이미지가 없어 해당 없다.
- 비공개 실명: 운영 기록 중 facteye poster 트리거에 피고인 실명 1건이 있다(P1-1에 포함).

## 직접 연 출처 (54개 주소, 날짜는 `article:published_time` 실측)
- 언론:
  - 스트레이트뉴스 315549 · 디지털타임스 12095903
  - 네이트 게재 조세일보·JTBC·아시아경제·파이낸셜뉴스·이데일리 5건 · 파이낸셜뉴스 202611210008075661 · 202611241523327008
  - 이투데이 2651127 · 한국일보 A2026112012360004227 · A2026112314520000253
  - 경인방송 484692 · KNN 유튜브 wKh7DRv_-ZI(oEmbed·설명)
  - 한민족센터 1441310·1441716 · 위키트리 1175512 · 매일신문 2026111715194447113
  - 주간경향 202611191906001 · 202611172107001 · 202611241345001 · YTN 0104_202611172014392751
  - 서울신문 20190817500025 · 20250828006004 · m.seoul 20240219500216
  - 인사이트 533359 · 뉴데일리 2025120500105 · 2024021900340 · biz.newdaily 2025091200158
  - 문화일보 11633654 · 시대 2026112413113720855 · 데일리안 1605720 · 프레시안 71404
  - 오마이뉴스 A0003200364 · A0003287499 · 전북일보 20260120500218
  - 다음 게재 경향 20240304111325021 · 세계일보 20261028511033 · 20250902517358
  - SBS Biz 20000301155 · 뉴시스 NISX20260618_0003673934 · NISX20250907_0003318800 · JIBS 62740 · 헤럴드경제(미주) 2025110303430536138
  - 한국경제 202611246119H · 서플(머니투데이) · 여행신문 500829
  - 법률신문 230164 · 뉴스핌 20261126001169 · 시사저널 395416
- 공공:
  - 국민참여입법센터 2214785 진행 상황
  - 식약처 m_209 seq=44207
  - 법무부 출입국 596834
  - 국가법령정보센터 lsiSeq=285733(본문은 korean-law 도구로 제6조의2 확인)
- 열지 못함: 국회전자청원 페이지(본문 75자 — 차단). 게시물이 "캡처 기준"이라고 밝혀 두었다.

## 최종 커밋 경로
**지금 커밋 가능 (9건)** — 각 id의 ko·en 파일과 poster 트리거
- `content/posts/{id}.md` · `content/posts-en/{id}.md` · `docs/triggers/poster-{id}-COMPLETE.md`. 대상 id:
  - `2026-11-21-bridgeissue-martial-law-poll-645`
  - `2026-11-21-realnewsrn-songdo-chinese-tourists-march`(P3-3 반영 권장)
  - `2026-11-22-drivingolddaddy-suneung-china-ai-cheating`
  - `2026-11-22-jinkyeongkim-cho-kuk-japan-entry-nsl-record`
  - `2026-11-23-ansanheart-kimminseok-jbnu-student-question`
  - `2026-11-24-elegantkorea-hongikpyo-unification-nominee`
  - `2026-11-24-pochack-household-register-100-chinese-claim`
  - `2026-11-24-rekor-choigyojin-nk-visits-2025`
  - `2026-11-28-pointofissue-foreigner-political-activity-unconformity`
- `docs/triggers/reviewer-83-poster-backlog-B-review-COMPLETE.md` · `instructions/reviewer/processed/83-poster-backlog-B-review.md`
- 주의: `cho-kuk`은 `nsl-repeal`에서 링크를 받는다. `nsl-repeal`이 뒤에 커밋돼도 문제는 없다(받는 쪽이 먼저 있으므로).

**수정 후 재검토 (7건)**:
- facteye
- hotnews24
- nsl-repeal
- geonwoovibes
- dexterlee
- nospin
- wikipost(nospin과 함께)

**이 묶음 밖(제외)**:
- 묶음 A(리뷰 82) 대상 전부: 기존 게시물 수정분 `M` 10쌍, 11-10~11-20 신규, merge·hold 트리거 등
- `gotdemcatch`·`attendkdz`, `docs/supervisor/drafts/…`, `docs/operations/hotlink-check-log.md`, uploader hotlink 트리거
- tester-01 관련 파일, `docs/tools/planner-07/…`, `history/*`
