# uploader-34 — 리뷰 82·83 지적 반영 (미커밋 게시물 21건) — COMPLETE

- 담당: 반공-업로더 (Opus 5.5) · 2026-12-01
- 오더: `instructions/uploader/processed/34-review-82-83-fixes.md`
- 한 일: 게시물·트리거 수정, `npm run validate:content`. 커밋·푸시·pull·빌드는 하지 않음.
- 원 매체 주소 찾는 법: 포털 페이지의 관련기사 링크·utm 값으로 원 기사 번호를 얻거나, 매체의 순차 기사 번호를 og:title로 훑음. 찾은 기사는 본문을 받아 인용 구절이 들어 있는지 대조함.

## 1. P1·P2 처리 (파일:줄은 수정 후 기준)
### 리뷰 82
| 항목 | 파일 | 처리 |
|---|---|---|
| P1-1 비공인 피고인 실명 | `content/posts/2026-11-16-instagram-martial-law-commanders-testimony.md:90-91`, en `:38-40` | '김 모 당시 수도방위사령부 군사경찰단장'·'김 전 단장', 소제목 '군사경찰단장 등 8명 1심', en 'a then-Capital Defense Command military police chief surnamed Kim'. 근거 트리거 2건(이 id, siryu.mag 병합)의 이름도 지움 |
| P2-1 구형 날짜 | 같은 파일 `:89`, en `:37` | 10월 29일 공판에서 사형 재구형(경향신문), 11월 5일 결심공판에서 선고기일 지정 |
| P2-2 뉴시스 7/24 포털 주소 | 같은 파일 `sources` | 원 매체 `https://www.newsis.com/view/NISX20260724_0003722772`로 교체. 최후진술 인용 2문장·각각 30년 구형이 원문과 일치 |
| P2-3 id 핸들 | 파일명 ko·en, 트리거 | `2026-11-16-instagram-martial-law-commanders-testimony` |
| P2-4 출처에 없는 문장 | `content/posts/2026-09-10-freedominnovation-nec-bill.md:118`, en `:36` | '위원은 청구 대상 아님' 삭제, 출처를 (한국일보·파이낸셜뉴스)로 |
| P2-5 중앙일보 포털 주소 | 같은 파일 `sources` | `https://www.joongang.co.kr/article/25480826`. 690건·45건·국정조사특위·진상규명위·인용문이 원문과 일치 |
| P2-6 채널A 포털 주소 | `content/posts/2026-07-04-idontknowpolitics-2018-freedom-deletion.md` `sources`·`:70`, en `:23` | 채널A 공식 유튜브 `https://www.youtube.com/watch?v=hTNfkwJGJ3w`(2018-02-04, 영상 설명에 리포트 전문). '약 40%/60%' → '6대4로 현행 유지 다수(이인영 의원 설명)를 40% 동의로 풀이' |
| P2-7 YTN 포털 주소 | `content/posts/2026-10-05-issueradar-nsc-cyber-sanctions-clash.md` `sources` | `https://www.ytn.co.kr/_ln/0101_202611080540318405`, name의 게재처 표기 삭제 |
| P2-8 연합뉴스 재게재·링크 소멸 | `content/posts/2026-09-28-drumtong119-jinsungjoon-nsl-past.md` `sources`·`:83`, en `:35` | 원 매체 주소를 찾지 못해 출처를 빼고 '미 국무부 입장' 문장을 삭제 |

### 리뷰 83
| 항목 | 파일 | 처리 |
|---|---|---|
| P1-1 피고인 비공인 실명 | `content/posts/2026-11-21-facteye-lee-daejangdong-5500-rebuttal.md:3·4·46`, en `:3·22` | '정 모 변호사'·'정 변호사', en 'a lawyer surnamed Jeong'. poster 트리거의 이름도 지움 |
| P2-1 포털 2건 | 같은 파일 `sources` | 조세일보 `https://www.joseilbo.com/news/htmls/2026/11/20261121580138.html`, JTBC `https://news.jtbc.co.kr/article/NB12329141`. X 글 인용·검사 발언 주장·형량이 원문과 일치 |
| P2-2 비공인 정당 직위자 실명 | `content/posts/2026-11-20-hotnews24-chief-justice-impeachment-taskforce.md:48`, en `:20` | 이름 삭제('민주파출소장 등'), en 'lawyer' 오역 삭제 |
| P2-3 포털 2건 | 같은 파일 `sources` | 아시아경제 `https://view.asiae.co.kr/article/2026112010261557061`, 파이낸셜뉴스 `https://www.fnnews.com/news/202611201246224079`. 다른 정당 관련 인용을 원문 구절로 맞춤 |
| P2-4 수치 불일치 | `content/posts/2026-11-21-instagram-nsl-repeal-bill-petition.md:66`, en `:23` | '하루 만에 반대 1만6천 건 이상'(뉴데일리 원문), 출처 name을 실제 제목으로 |
| P2-5 다음 게재·매체명 누락 | `content/posts/2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024.md` `sources` | 서울신문 2024-03-04 원 기사(입당)로 교체 |
| P2-6 출처에 없는 '출마' | 같은 파일 `:48`, en `:22` | '국민의힘 후보로 등록'으로 고치고 데일리안 2024-03-21 후보등록 기사 추가 |
| P2-7 집계 사이트 | `content/posts/2026-11-25-threads-ahncheolsoo-kanggeumsil-china-spy-remark.md` `sources` | 머니투데이 `https://www.mt.co.kr/politics/2026/11/25/2026112508355576194` |
| P2-8 포털 1건 | `content/posts/2026-11-25-nospin-china-group-visa-free-extension-2027.md` `sources` | 이데일리 `https://www.edaily.co.kr/News/Read?newsId=01872886645649656&mediaCodeNo=257` |

## 2. id 날짜 변경 (새 id만 · 원문 게시 시각은 shortcode 해석 KST)
| 새 id | 원문 게시 시각 |
|---|---|
| 2026-11-20-bridgeissue-martial-law-poll-645 | 2026-11-20 15:52 |
| 2026-11-20-hotnews24-chief-justice-impeachment-taskforce | 2026-11-20 17:33 |
| 2026-11-20-realnewsrn-songdo-chinese-tourists-march | 2026-11-20 11:45 |
| 2026-11-21-drivingolddaddy-suneung-china-ai-cheating | 2026-11-21 17:02 |
| 2026-11-18-instagram-cho-kuk-japan-entry-nsl-record | 2026-11-18 03:05 |
| 2026-11-21-instagram-nsl-repeal-bill-petition | 2026-11-21 20:09 |
| 2026-11-22-ansanheart-kimminseok-jbnu-student-question | 2026-11-22 21:09 |
| 2026-11-23-elegantkorea-hongikpyo-unification-nominee | 2026-11-23 19:49 |
| 2026-11-01-pochack-household-register-100-chinese-claim | 2026-11-01 23:18 |
| 2026-11-17-rekor-choigyojin-nk-visits-2025 | 2026-11-17 23:40 |
| 2026-11-25-threads-ahncheolsoo-kanggeumsil-china-spy-remark | 2026-11-25 18:23 (Threads) |
| 2026-11-25-nospin-china-group-visa-free-extension-2027 | 2026-11-25 17:38 |
| 2026-11-27-pointofissue-foreigner-political-activity-unconformity | 2026-11-27 11:06 |
| 2026-11-16-instagram-martial-law-commanders-testimony | 2026-11-16 13:16 (날짜 같음, P2-3 핸들만) |
- 날짜가 같아 그대로 둔 것: facteye(11-21 16:05), geonwoovibes(11-23 05:03), wikipost(11-25 10:50).
- 함께 바꾼 것: 각 ko·en 파일명과 frontmatter id, poster 트리거 파일명·본문, 상호 링크.
  - 배포된 `2026-09-28-geonwoo-state-system-decade` ko·en의 nsl-repeal 링크(본문 변경은 이 링크뿐)
  - cho-kuk ↔ nsl-repeal, nsl-repeal → 안철수·강금실 발언 게시물, wikipost ↔ nospin
  - 병합·보류 트리거 6건(wend.mag·hotnews24_today·siryu.mag·lim_resident DgKBxnRE2fK·o_oye_j)과 `docs/supervisor/drafts/2026-09-28-held-recheck.md`의 id 표기
- 미배포라 moved-ids는 등록하지 않음. `history/*`의 과거 기록은 손대지 않음.

## 3. P3 반영
- 리뷰 83:
  - P3-3: realnewsrn en description 149자.
  - P3-2: bridgeissue 인용을 원문대로 '내란죄를 범했다'·'공감' 76.0%로(ko·en).
  - P3-4: nospin 법무부 인용 "전혀 검토한 바 없음"(알림 원문 구절 확인).
  - P3-5: nsl-repeal 출처를 (문화일보·시대)로.
  - P3-8: wikipost 출처를 (뉴시스·JIBS)로.
  - P3-6: geonwoovibes '당시 국회부의장'(제목·요약·en), 뉴데일리 원문 "저는 친명도 아니고 반명도 아니다"를 인용.
- 리뷰 82:
  - P3-9: instagram-lee en imageCaption 202자 → 139자, alt 'raising a hand'. 배포된 id라 id는 유지.
  - P3-12: freedominnovation en 'deputy special counsel', 마지막 문장을 둘로 나눔.
- 트리거 기록 정정(리뷰 83 P3-9~16):
  - facteye·hotnews24·realnewsrn·geonwoovibes의 '출처'·'validate' 줄 정정을 각 트리거 끝에 덧붙임.
  - fwing2025 병합 트리거에 11/23 추가분 기록을 보완함.
- 반영하지 않은 P3: 리뷰 82 P3-1~8·10·11·13, 리뷰 83 P3-7(연합뉴스 한민족센터 → yna 원 주소). 모두 선택 항목.
- 날짜 갱신: freedominnovation·idontknowpolitics·drumtong의 ko `updatedAt`, en `translatedAt` 2026-12-01. instagram-lee en `translatedAt` 2026-12-01.

## 4. validate
- `npm run validate:content` → **R=0**, 464건(ko 232·en 232) 통과.
- 경고 22건(직전 23건). realnewsrn 경고가 해소됐고, 새 경고 0, 이번 대상 id의 경고 0.

## 5. 저장소 독립·민감정보 grep (바꾼 파일 75개)
- 패턴: pre-commit 패턴, 임시 경로, 메일 도메인, 이번에 지운 실명 3개(본문·en 로마자 포함), 포털·집계 주소(nate·daum·supple·소멸한 재게재 링크).
- 옛 id: 이번에 바꾼 13개 + `content/moved-ids.txt`.
- 결과: 0건.
  - 예외 1건: held-recheck 34줄의 moved-ids 항목. 이번 작업과 무관한 예전 기록이라 그대로 둠.
- 저작자 이름·다른 서비스명·홈 경로 0건.

## 6. 남은 것·참고
- 리뷰 83 P3-1 판단 근거는 위 표에 있다. cho-kuk(11-18)·pochack(11-01)·rekor(11-17)는 원문이 사이트 게시보다 각각 4·23·7일 앞섬. 본문 서두의 원문 날짜와 일치함.
- 제안(미실행): id에 사람 이름처럼 읽히는 계정 핸들이 남은 게시물이 3건(cho-kuk·nsl-repeal 게시물, 안철수·강금실 발언 게시물) 있음. 리뷰 82 P2-3과 같은 기준을 적용할지는 슈퍼바이저가 판단. 미배포라 지금 바꾸면 이전 절차가 필요 없음.

## 7. 바뀐 파일 전체
- 게시물(ko·en 각각):
  - 리뷰 82 대상
    - 2026-11-16-instagram-martial-law-commanders-testimony(새 이름)
    - 2026-09-10-freedominnovation-nec-bill
    - 2026-07-04-idontknowpolitics-2018-freedom-deletion
    - 2026-09-28-drumtong119-jinsungjoon-nsl-past
    - 2026-10-05-issueradar-nsc-cyber-sanctions-clash(ko만)
  - 리뷰 83 대상 16건(위 id 표의 13건 + facteye·geonwoovibes·wikipost)
  - 배포분 2건: 2026-11-13-instagram-lee-nk-detainees-2025(en만), 2026-09-28-geonwoo-state-system-decade(링크)
- 트리거:
  - `docs/triggers/poster-{위 신규 id}-COMPLETE.md` 17개(이름 변경 14 포함)
  - `docs/triggers/poster-2026-11-13-instagram-lee-nk-detainees-2025-COMPLETE.md`
  - `docs/triggers/poster-merge-{siryu.mag-Dfo4xI3SYQS, fwing2025-DfTg_EiMrN7, shine_freedom1994-DgCVy6zmZDW, got_dem_catch-DfEk_tVT8oL, real_news_rn-DfWtkF8P5tx, wend.mag-DgKD7tSx0Vs, hotnews24_today-DgHkcFyAZDr}-COMPLETE.md`
  - `docs/triggers/poster-hold-{lim_resident-DgKBxnRE2fK, o_oye_j-DgPq24YktfS}-COMPLETE.md`
- 기타:
  - `docs/supervisor/drafts/2026-09-28-held-recheck.md`(id 표기)
  - 이 트리거
  - `instructions/uploader/processed/34-review-82-83-fixes.md`(이동)
  - `history/2026-12-01.md`

## 34-1 (2026-12-01, 슈퍼바이저 결정: 이름처럼 읽히는 핸들 → 플랫폼명)
- 바꾼 id(새 id만):
  - `2026-11-18-instagram-cho-kuk-japan-entry-nsl-record` (원문 인스타그램)
  - `2026-11-21-instagram-nsl-repeal-bill-petition` (원문 인스타그램)
  - `2026-11-25-threads-ahncheolsoo-kanggeumsil-china-spy-remark` (원문 스레드)
- 함께 바꾼 것:
  - ko·en 파일명과 frontmatter id, poster 트리거 3건의 파일명·본문.
  - 상호 링크: cho-kuk ↔ nsl-repeal, nsl-repeal → threads 게시물, 그리고 배포된 `2026-09-28-geonwoo-state-system-decade` ko·en의 nsl-repeal 링크.
  - 병합·보류 트리거 3건(wend.mag DgKD7tSx0Vs·hotnews24_today DgHkcFyAZDr·lim_resident DgKBxnRE2fK), `docs/supervisor/drafts/2026-09-28-held-recheck.md`, 이 트리거의 id 표기.
- attribution의 원문 핸들은 그대로 둠. moved-ids 미등록(미배포).
- validate: R=0, 경고 22건(34와 같음), 새 경고 0, 대상 id 경고 0.
- grep: 옛 id 3개와 pre-commit 패턴 모두 0건. 대상은 content·poster 트리거·이 트리거·held-recheck.
- 위 §6의 제안은 이것으로 처리됨.

## 34-2 (2026-12-01, 리뷰 84 P2-A·P3-1)
- P2-A `content/posts/2026-09-10-freedominnovation-nec-bill.md:118`, en `:36`:
  - 한국일보 2026-11-24 05:00 기사(https://www.hankookilbo.com/news/article/A2026112314580000482)를 직접 열어 대조함.
  - "발부 여부는 아직 보도되지 않았다"를 결과 문장으로 바꿈: 11/23 심문 뒤 7명 기각("구속의 필요성 및 상당성을 인정하기 어렵다"), 개표상황표 위조·은닉 혐의 시·도 선관위 직원 1명 발부(증거인멸 염려), 특검 재청구 방침.
  - sources에 이 기사를 추가함.
- P2-A `:120`, en `:38`:
  - 같은 기사에는 '개표 결과가 달라졌다'는 표현이 없다.
  - 기사에 있는 것은 특검 관계자의 주장이다. 투표자 수 허위 입력이 시간대별 통계를 왜곡해 투표 여부 결정에 영향을 미쳤다는 것이다.
  - 그래서 문장을 세 부분으로 나눔: 법원 결정은 영장 단계뿐이고 유무죄 판단은 없음 / 특검의 '영향' 주장은 주장으로 표기 / 당선자 등 선거 결과가 바뀌었다는 발표·판단은 확인한 보도에 없음. 위·변조와 허위 입력은 모두 '특검이 적용한 혐의'로 명시함.
- P3-1: 이 트리거 :55·:89에 남아 있던 이름처럼 읽히는 핸들을 일반 표현으로 바꿈.
- updatedAt·translatedAt는 2026-12-01 그대로(오늘 수정).
- validate와 grep 결과는 아래 줄에 적음.
- validate R=0, 경고 22건(같음), 새 경고 0, freedominnovation 경고 0. grep(pre-commit 패턴·이름형 핸들·포털 주소): 바꾼 3개 파일 0건.
