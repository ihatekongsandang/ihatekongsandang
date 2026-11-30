# 리뷰 82 — 미커밋 게시 산출물 묶음 A(16건) 검토 — 완료 트리거

- 담당: 반공-리뷰어 (claude-opus-5-5) · 2026-11-30
- 오더: `instructions/reviewer/processed/82-poster-backlog-A-review.md`
- 기준: `docs/poster/guide.md` 전체, `planning/card-image-policy.md` §3·§4.5, `content/README.md`, PRD §5.4(원 매체 URL)·§6③(실명 예외)
- 실행 범위: 읽기, grep, curl·WebFetch, `npm run validate:content`만 했다. 파일 수정·git 쓰기·빌드는 하지 않았다.
- 방법
  - 대상: 수정 10건은 `git diff`로 추가된 줄 전부, 새 게시물 6건은 ko·en 전문.
  - 출처 대조: 리뷰어와 그 하위 점검 4개가 sources[]·원문 SNS(embed)를 **직접 열었다**(약 90개 URL). 열지 못한 출처는 아래에 "열람 불가"로 적었다.
  - 직접 재확인: 아래 P1·P2는 리뷰어가 원문을 다시 열어 문장을 대조했다(쿠키뉴스·경향·이투데이·한국일보·YTN·데일리안·한민족센터 페이지). 이미지 1장(쿠키뉴스 og:image)은 원본을 받아 Read로 직접 봤다.

## 판정 요약
🟡 **부분 통과**

- P1 1건, P2 8건(게시물 5건). P1·P2가 있는 5건만 고친 뒤 다시 본다.
- 나머지 11건은 P3만 있어 **그대로 커밋할 수 있다**. P3는 다음 묶음에서 고친다.

| # | id | 종류 | 판정 | 요지 |
|---|---|---|---|---|
| 1 | 2026-07-04-idontknowpolitics-2018-freedom-deletion | 병합 | **P2** | 채널A 출처가 포털(다음) 주소 |
| 2 | 2026-09-10-freedominnovation-nec-bill | 병합 | **P2** | 출처에 없는 "위원은 청구 대상 아님" 문장, 포털(네이트) 주소 |
| 3 | 2026-09-16-pickmag-china-visa-free-petition | 병합 | 통과(P3) | 수치 단서·출처 귀속 |
| 4 | 2026-09-28-drumtong119-jinsungjoon-nsl-past | 병합 | **P2** | 연합뉴스 출처가 재게재 사이트이고 링크가 죽음 |
| 5 | 2026-09-28-firstincome-kctu-spy-case-summary | 병합 | 통과(P3) | 당선 근거 출처·단정 문장 |
| 6 | 2026-09-28-geonwoo-state-system-decade | 병합 | 통과(P3) | 출처 없는 단정 1문장 |
| 7 | 2026-09-30-hagonolza-lee-case-dismissal-two-routes | 갱신 | 통과(P3) | "부칙" 표현 |
| 8 | 2026-10-05-issueradar-nsc-cyber-sanctions-clash | 병합 | **P2** | YTN 출처가 포털(네이트) 주소. 원 주소 확인됨 |
| 9 | 2026-10-09-gotdemcatch-lee-five-trials-suspended | 병합 | 통과(P3) | 카드 금액 800억 표기 |
| 10 | 2026-10-14-wikipost-dp-shincheonji-members | 병합 | 통과(P3) | 발언 주체 문장이 모호함 |
| 11 | 2026-11-10-attendkdz-police-university-abolition-review | 새 게시 | 통과(P3) | 제목 "표결 없음" 표현 |
| 12 | 2026-11-13-instagram-lee-nk-detainees-2025 | 새 게시 | 통과(P3) | 영어 caption 202자, alt |
| 13 | 2026-11-14-focusonemag-opcon-usfk-csis | 새 게시 | 통과(P3) | 따옴표 인용·귀속 |
| 14 | 2026-11-15-3gnrright-nov7-rally-media | 새 게시+병합 2 | 통과(P3) | "날치기" 출처 귀속 |
| 15 | 2026-11-16-chanhyeokgim-martial-law-commanders-testimony | 새 게시+병합 1 | **P1** | 비공인 피고인 실명, 구형 날짜 오류, 포털 주소, id에 개인 이름형 핸들 |
| 16 | 2026-11-20-kimmeengeon-martial-law-not-insurrection | 새 게시 | 통과(P3) | 제목 인용 축약 |

---

## 점검 결과 (오더 1~7)

### 1. 사실 대조
- P1·P2 외의 인용·날짜·수치·발언자·직함은 열어 본 원문과 일치했다. 게시물별 확인 내역은 P 목록과 아래 "열람 불가"를 함께 본다.
- 일치를 확인한 주요 기사:
  - 중앙일보 11/6, 뉴시스 9/4, 쿠키뉴스 2025-12-04·11-13, 프레시안 12/3·12/4
  - 시사저널·뉴데일리 11/10, 문화일보·파이낸셜뉴스 11/14
  - 국민일보·이투데이·주간경향 11/19~20, 헤럴드경제 1/13, 서울경제 9/21
  - 경향신문 11/19·11/5, 서울경제·국민일보(특검법), 뉴스토마토 11/4, YTN 8/12·11/8
  - 법률신문·뉴시스(2018), 아시아경제 2026-04-03, 뉴데일리 2025-02-21

### 2. 실명 규칙
- **P1 1건**(chanhyeokgim, 아래 P1-1).
- 나머지 인물은 문제없다.
  - 공인: 대통령·국회의원·장관·장성급(이진우·여인형·구삼회·방정환)·전 대통령·대변인.
  - 비공인(억류자·질문 기자·선관위 직원·게시자)은 실명이 없다.
- 이름 목록 대조 표는 저장소 밖 임시 폴더에 두었는데, 정리되어 이번에는 쓸 수 없었다. 그래서 4개 점검이 게시물 전문을 읽고 사람 이름을 한 명씩 판정하는 것으로 대신했다.

### 3. 이미지
- 이미지 블록이 바뀐 것은 새 게시물 1건(instagram-lee, news)뿐이다. 수정 10건의 image·caption 줄은 diff에서 바뀌지 않았다.
- instagram-lee(news) 확인 결과:
  - 쿠키뉴스 og:image는 200, 원본 1920×1259다.
  - 직접 보니 대통령 1인이 외신 기자회견 연단에 있는 사진이다. 원 기사 사진 설명("3일 청와대 영빈관 … 외신 기자회견에서 발언 … 연합뉴스")과 caption·credit이 일치한다.
  - 같은 사건 당일 사진(4a)이다. 워터마크 없음, 400px 이상, 사용 1건.
- 기존 이미지 핫링크 2건(월요신문·서울신문)은 200이다. public 3건은 파일이 있다.

### 4. 영어본
- 번역은 대체로 충실하다.
- 영어 description은 모두 160자 이하(150~157자)다.
- 영어 caption은 instagram-lee가 202자로 160자를 넘는다(P3-9).
- 기존분 hagonolza 307자·wikipost 234자는 이번 diff가 아니다(기록만).

### 5. 병합
- 병합 대상은 모두 같은 사안이다. 기존 서술과 충돌하는 곳은 없다.
- 수정 10건 모두 ko `updatedAt`을 갱신했다.
- hagonolza 11/21 갱신은 전용 트리거가 없다. 근거는 `docs/supervisor/drafts/2026-09-28-held-recheck.md`의 11/20·11/21 기록이다. 그 기록의 updatedAt(11-20 → 11-21)이 서로 다르니, 다음 갱신 때 기록을 맞춘다(기록만).

### 6. validate
- `npm run validate:content`: **R=0**, 232/232건 통과.
- 전체 경고 23건. 대상 16건의 경고는 **0건**이다.
- 23번째 경고(`posts-en/2026-11-21-realnewsrn-…` description 165자)는 리뷰 83 대상이다.

### 7. 저장소 독립·민감정보 grep
- 대상 파일 52개를 확인했다: 게시물 ko·en 32개 + 근거 트리거 20개.
- 결과
  - pre-commit 패턴 0건
  - 옛 id(`content/moved-ids.txt` 1열) 0건
  - 홈·시스템 임시 폴더 절대경로 0건
  - 사진 저작자 이름 0건
- id 규칙 위반 1건(P2-3)이 있다.

---

## P 목록 (파일:줄 · 수정안)

### P1
- **P1-1** `content/posts/2026-11-16-chanhyeokgim-martial-law-commanders-testimony.md:90-91`, `content/posts-en/…:38-39` — **비공인 피고인 실명**
  - 본문 :90-91에 실명으로 적힌 당시 수도방위사령부 군사경찰단장(이 트리거에는 이름을 쓰지 않는다)은 10월 30일 1심 무죄, 특검 항소로 **형사 피고인**이다.
  - 출처(이투데이 10/30)에 계급이 없다. 군사경찰단장은 장성급 직위로 확인되지 않는다. 따라서 guide §2에 따라 비공인(대령 이하 포함)으로 보고, 게시물 처음부터 끝까지 이니셜로 둔다.
  - 수정안: ko "김 모 당시 수도방위사령부 군사경찰단장(김○○)" / "김 전 단장". en "a then-Capital Defense Command military police chief surnamed Kim" / "Kim". 소제목의 실명("… 전 단장 1심")도 "군사경찰단장 등 8명 1심"으로 바꾼다.

### P2
- **P2-1** `…-11-16-chanhyeokgim-…md:89`, en `:37` — **구형 날짜 오류**
  - 지금 문장: "특검은 11월 5일 항소심 결심공판에서 … 다시 사형을 구형".
  - 경향신문 11/5 원문은 "지난달 29일 공판에서 … 1심과 같은 사형을 구형했다"이다. 리뷰어가 직접 열어 확인했다.
  - 수정안: "특검은 10월 29일 공판에서 다시 사형을 구형했고, 11월 5일 결심공판에서 재판부는 선고기일을 2027년 1월 26일로 정한 것으로 보도됨".
- **P2-2** `…-11-16-chanhyeokgim-…md:23-24` — sources 뉴시스 7/24가 포털(네이트) 주소다(PRD §5.4).
  - 원 매체 주소를 찾지 못했다(뉴시스 사이트 검색 후보 9건 모두 무관).
  - 수정안: 원 주소를 찾아 바꾼다. 못 찾으면 이 출처를 빼고 이진우 30년 구형 문장은 서울경제 9/21 등 남은 출처 범위로 줄인다.
- **P2-3** `…-11-16-chanhyeokgim-…` **id·파일명** — id에 개인 이름형 핸들 `chanhyeokgim`이 있다.
  - 같은 게시자의 11-13 게시물 트리거(:9)는 "핸들이 개인 이름을 담은 형태라 id에는 넣지 않고 `instagram`을 씀"이라고 판단했다. 이번 건은 그 판단과 모순되고 guide §4(id에 비공인 실명·로마자 금지)에도 어긋난다.
  - 아직 게시되지 않았으므로 id 이전 절차 없이 바꿀 수 있다.
  - 수정안: `2026-11-16-instagram-martial-law-commanders-testimony`. ko·en 파일명, 트리거 2건의 id 표기(`poster-2026-11-16-…`, `poster-merge-siryu.mag-…`)를 함께 바꾼다.
- **P2-4** `content/posts/2026-09-10-freedominnovation-nec-bill.md:118`, en `:36` — **출처에 없는 문장**
  - 문장: "중앙선관위 위원은 청구 대상에 들지 않았다고 전해짐"(한국일보).
  - 한국일보 11/18 본문에는 '위원'이 "선관위원 및 직원들의 외유성 출장" 의혹 나열에만 나온다. 청구 대상에서 빠졌다는 말은 없고, 파이낸셜뉴스 11/23에도 없다(리뷰어 직접 확인).
  - 수정안: 이 문장을 지운다. 같은 줄의 "중앙선관위 직원 3명과 시·도 선관위 직원 5명" 구분은 파이낸셜뉴스 11/23에만 있으므로 출처 표기를 "(한국일보·파이낸셜뉴스)"로 고친다.
- **P2-5** `…-09-10-freedominnovation-nec-bill.md:77-79` — 중앙일보 [단독] 출처가 네이트 주소다.
  - 수정안: joongang.co.kr 원 기사 주소로 바꾼다. 못 찾으면 이 출처와 :119의 중앙일보 단독 내용(690건·투표록 봉인 해제 등)을 뺀다.
- **P2-6** `content/posts/2026-07-04-idontknowpolitics-2018-freedom-deletion.md:30-33` — 채널A 2018-02-04 출처가 `v.daum.net` 주소다.
  - 수정안: 채널A(ichannela.com) 원 주소로 바꾼다. 못 찾으면 출처를 빼고 :70의 40%/60%·추미애·자유한국당 문장을 다른 원 매체 보도로 대조하거나 줄인다.
  - 함께 고칠 것: "현행 유지 약 60%"는 원문의 "6대4"에서 계산한 값이다. "6대4로 현행 유지가 다수"로 적는다.
- **P2-7** `content/posts/2026-10-05-issueradar-nsc-cyber-sanctions-clash.md:38-40` — YTN 출처가 네이트 주소다.
  - 원 주소를 확인했다(리뷰어 직접 열람): `https://www.ytn.co.kr/_ln/0101_202611080540318405`, og:title "대북제재 엇박자?...외교부 "검토중" vs 통일부 "제재 도움 안 돼"", 2026-11-08 05:40.
  - 수정안: url을 이 주소로 바꾸고 name에서 "(네이트 뉴스 게재)"를 지운다. 본문 인용은 원 기사와 일치하므로 그대로 둔다.
- **P2-8** `content/posts/2026-09-28-drumtong119-jinsungjoon-nsl-past.md:46-48` — 연합뉴스 출처가 재게재 사이트(한민족센터) 주소이고, 지금 "존재하지 않는 링크"(73바이트 응답)다.
  - 원 매체 URL 원칙(PRD §5.4)에 어긋난다. 답변이 정청래 건에 대한 것인지 진성준 질의에 대한 것인지도 대조할 수 없다.
  - 수정안: 연합뉴스(yna.co.kr) 원 기사로 바꾸고 질의 대상을 확인해 name을 맞춘다. 못 찾으면 출처를 빼고 :83 끝 문장("미 국무부는 … 입장을 낸 것으로 보도됐습니다")을 지운다.

### P3 (다음 묶음)
- **P3-1** firstincome `:98`
  - 당선 근거에 매일신문(2024-03-12, 후보 선출 기사)이 들어 있다. 당선 근거는 경향신문만 남긴다.
  - 같은 줄 "헌법재판소는 … 파면을 결정했습니다"는 운영자 단정이다. "~결정한 것으로 보도됨"으로 바꾸고 출처(뉴시스 2025-04-04)를 더한다.
  - 영상 자막 기반 문장(:93·96)은 트리거에 자막 확인 기록이 있다. 리뷰 쪽에서는 영상을 열지 못했다(열람 불가).
- **P3-2** geonwoo `:62` "국정원법에서 국내 정보 수집 직무를 뺀 것은 2020년 12월 법 개정입니다"는 출처 없는 단정이다. "~로 보도됨"과 출처를 단다.
  - :63의 "공안 정세 분석 등 일부 업무"는 대검 공안기획관 업무다.
  - Threads 원문(@eric.kim.official)은 지금 "Thread not available"이라 대조하지 못했다(삭제 가능성).
- **P3-3** hagonolza `:92`, en `:32` — 경향·서울경제에는 "부칙"이라는 말이 없고 "즉시 시행"만 있다. "부칙에 따라"를 지운다.
- **P3-4** pickmag
  - `:81` 3,103명은 "입국규제·여권 위변조 등 사유를 포함한 수치"(파이낸셜뉴스)라는 단서를 단다.
  - `:80` 거주자 단서의 출처는 파이낸셜뉴스만이다.
  - `:83` "법무부에 따르면" 정정은 "송 의원이 법무부 등에서 받은 자료"로 완화한다.
- **P3-5** gotdemcatch `:94` — 카드의 "800억"은 보도상 800만 달러(중앙일보)와 다르다는 점을 적는다.
  - `:81` 카드 5번(위증교사 "1심 유죄, 2심 진행중")은 '유죄확정'이 아니다.
  - en `:30`의 "with no caption saying …"를 고친다.
- **P3-6** wikipost `:66`
  - 지금 문장은 "박선원 최고위원이 … 대조한 것이 '불법'이라며 … 김 대표 측을 지목"이다. 쿠키뉴스 원문상 "불법"과 "김 대표 쪽에서 흘렸다"는 모두 최민희 최고위원의 말이다(리뷰어 직접 확인).
  - 지금 문장도 주어가 최 최고위원으로 읽히지만, 박 최고위원이 말한 것으로 오독할 수 있다.
  - 수정안: "최 최고위원은 박선원 최고위원이 신천지 명단과 당원 명부를 대조한 것을 '불법'이라고 말했고 …".
- **P3-7** attendkdz `:3` "표결이나 확정안은 없음" → "표결 보도 없고 확정안도 없다는 입장".
  - description의 "당 지도부는"은 원문이 익명 "당 지도부 핵심 관계자"이므로 그렇게 고친다.
  - `publishedAt` 11-11과 id 11-10의 차이는 사이트 게시일과 원문 게시일의 차이라 정상이다.
- **P3-8** focusonemag `:39` "그런 얘기가 있다"는 원문이 "…라는 얘기가 있다"이므로 따옴표를 뺀다. 2만8500명의 출처에 문화일보를 더한다.
- **P3-9** instagram-lee en `:6` imageCaption이 202자다. 영빈관·행사명을 줄여 160자 안으로 맞춘다. en `:5` "raising his hands"는 "raising a hand"로 고친다.
- **P3-10** 3gnrright `:58` "날치기" 출처는 주간경향·매일신문이다. 데일리안 본문에는 이 말이 없다(리뷰어 직접 확인).
- **P3-11** kimmeengeon `:3` 제목 큰따옴표 안 문구가 원문("대통령이 헌법규정에 따라 계엄을 선포했고, 국회의 해제요구에 따라 계엄을 해제했는데, 어떻게 내란인가?")을 줄인 것이다. 뜻은 같지만 따옴표를 홑따옴표 요지로 바꾸거나 원문 어구를 쓴다.
  - speaker "비례대표"는 열어 본 기사에 없다(확인 필요).
- **P3-12** freedominnovation en `:35` "special assistant counsel"을 "deputy special counsel"로 고친다.
  - :120 "선거 부정이 있었다는 발표나 판단은 보도되지 않았습니다"는 "선거 결과가 바뀌었다는 발표·판단은 없고, 위·변조는 특검의 혐의 내용"으로 나눠 적는다.
- **P3-13** 출처 날짜·제목 미세 차이 (기록만):
  - 뉴데일리 2018 게재 KST 2/2
  - 아이뉴스24 10/29
  - 경향 drumtong name 실제 제목과 다름
  - news1 name "(2보)" 누락
  - 주간경향 kimmeengeon name 표기
  - 뉴데일리 nd2 소제목

### 열람 불가(검증하지 못한 것 — 결함 아님, 트리거 기록에 의존)
- 인스타 릴스 영상 프레임·재생시간·표지 문구, 게시 시각
  - embed에는 캡션만 나온다.
  - 업로더 트리거에 "1초 간격 자막 전수 확인"이 적힌 건이 4건 있다(instagram-lee·chanhyeokgim·firstincome·kimmeengeon 카드).
- Threads @eric.kim.official 원문(지금 접근 불가).
- 채널A·중앙일보·뉴시스(7/24)·연합뉴스 원 기사 주소(P2-2·5·6·8).

---

## 그대로 커밋 가능한 id (11건, P3는 다음 묶음)
- 2026-09-16-pickmag-china-visa-free-petition
- 2026-09-28-firstincome-kctu-spy-case-summary
- 2026-09-28-geonwoo-state-system-decade
- 2026-09-30-hagonolza-lee-case-dismissal-two-routes
- 2026-10-09-gotdemcatch-lee-five-trials-suspended
- 2026-10-14-wikipost-dp-shincheonji-members
- 2026-11-10-attendkdz-police-university-abolition-review
- 2026-11-13-instagram-lee-nk-detainees-2025
- 2026-11-14-focusonemag-opcon-usfk-csis
- 2026-11-15-3gnrright-nov7-rally-media
- 2026-11-20-kimmeengeon-martial-law-not-insurrection

커밋 경로:
- 위 11건의 `content/posts/{id}.md`와 `content/posts-en/{id}.md`
- 근거 트리거
  - `docs/triggers/poster-merge-bridge.issue-Dfx9CgdTrZa-COMPLETE.md`
  - `docs/triggers/poster-merge-issue_target-Df1F_i2vkWC-COMPLETE.md`
  - `docs/triggers/poster-merge-choe.won_seok-DfyeRaKq_t5-COMPLETE.md`
  - `docs/triggers/poster-merge-korea_nemo-DgFO3F_h4wb-COMPLETE.md`
  - `docs/triggers/poster-merge-eric.kim.official-DgLcYhlE1Ai-COMPLETE.md`
  - `docs/triggers/poster-2026-10-09-gotdemcatch-lee-five-trials-suspended-merge-DfhVryWha8y-COMPLETE.md`
  - `docs/triggers/poster-merge-hotnews24_today-DfwnU4QAuH4-COMPLETE.md`
  - `docs/triggers/poster-2026-11-10-attendkdz-police-university-abolition-review-COMPLETE.md`
  - `docs/triggers/poster-2026-11-13-instagram-lee-nk-detainees-2025-COMPLETE.md`
  - `docs/triggers/poster-2026-11-14-focusonemag-opcon-usfk-csis-COMPLETE.md`
  - `docs/triggers/poster-2026-11-15-3gnrright-nov7-rally-media-COMPLETE.md`
  - `docs/triggers/poster-merge-haru_wiki_day-Dfi6IFEyCa7-COMPLETE.md`
  - `docs/triggers/poster-merge-issue_target-Dfe1ecymuLS-COMPLETE.md`
  - `docs/triggers/poster-2026-11-20-kimmeengeon-martial-law-not-insurrection-COMPLETE.md`
- `docs/triggers/reviewer-82-poster-backlog-A-review-COMPLETE.md`
- `instructions/reviewer/processed/82-poster-backlog-A-review.md`

주의:
- hagonolza 갱신 근거인 held-recheck 파일은 묶음 B 대상 기록도 함께 바뀌어 있다. 그 파일의 커밋 여부는 리뷰 83과 맞춰 정한다.
- `docs/supervisor/drafts/2026-09-28-held-recheck.md`는 이번 리뷰에서 hagonolza 기록(11/20·11/21)만 확인했다.

## 수정 후 재검토 필요 id (5건)
| id | 고칠 것 |
|---|---|
| 2026-11-16-chanhyeokgim-martial-law-commanders-testimony | P1-1 · P2-1 · P2-2 · P2-3 (id 변경 포함, 근거 트리거 `poster-2026-11-16-…`·`poster-merge-siryu.mag-…` 함께) |
| 2026-09-10-freedominnovation-nec-bill | P2-4 · P2-5 (근거 `poster-merge-fwing2025-…`. 11/23 추가분의 기록이 트리거에 없으므로 보완) |
| 2026-07-04-idontknowpolitics-2018-freedom-deletion | P2-6 (근거 `poster-merge-shine_freedom1994-…`) |
| 2026-09-28-drumtong119-jinsungjoon-nsl-past | P2-8 (근거 `poster-merge-got_dem_catch-…`) |
| 2026-10-05-issueradar-nsc-cyber-sanctions-clash | P2-7 (주소 교체뿐 — 슈퍼바이저 diff 확인으로 갈음 가능, 근거 `poster-merge-real_news_rn-…`) |
