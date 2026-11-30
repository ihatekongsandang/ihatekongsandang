# 리뷰 84 — 업로더 34·34-1 반영분 재검토 (리뷰 82 대상) — 완료 트리거

- 담당: 반공-리뷰어 (claude-opus-5-5) · 2026-12-01
- 오더: `instructions/reviewer/processed/84-uploader-34-recheck-82.md`
- 근거: `docs/triggers/reviewer-82-poster-backlog-A-review-COMPLETE.md`, `docs/triggers/uploader-34-review-82-83-fixes-COMPLETE.md`(34·34-1)
- 이번에 한 일: 읽기, grep, curl·WebSearch, `npm run validate:content`. 파일 수정·git 쓰기·빌드는 하지 않았다.

## 판정
🟡 **조건부**

- 리뷰 82의 P1 1건과 P2 8건은 **모두 바르게 반영**됐다.
- 반영 과정에서 새 P2 2건이 생겼다.
  - freedominnovation: 갱신일을 12-01로 올린 탓에 "아직 보도되지 않았다" 문장이 틀린 말이 됐다.
  - geonwoo: 배포 게시물이 미배포 게시물로 링크한다. 커밋 순서를 맞춰야 한다.
- 나머지 5건은 커밋해도 된다.

| id | 판정 | 요지 |
|---|---|---|
| 2026-11-16-instagram-martial-law-commanders-testimony | ✅ 통과 | P1-1·P2-1·2·3 반영 확인 |
| 2026-07-04-idontknowpolitics-2018-freedom-deletion | ✅ 통과 | 채널A 공식 유튜브로 교체, 설명문 전문과 대조 일치 |
| 2026-09-28-drumtong119-jinsungjoon-nsl-past | ✅ 통과 | 출처와 국무부 문장 삭제 확인 |
| 2026-10-05-issueradar-nsc-cyber-sanctions-clash | ✅ 통과 | YTN 원 주소로 교체 확인 |
| 2026-09-10-freedominnovation-nec-bill | **P2** | 영장 결과(11/24: 1명 발부·7명 기각)가 이미 보도됐는데, 12-01 갱신본에 "아직 보도되지 않았다"고 적혀 있다 |
| 2026-09-28-geonwoo-state-system-decade (diff) | **P2(커밋 순서)** | 링크 대상 `2026-11-21-instagram-nsl-repeal-bill-petition`이 미배포다 |
| en 2026-11-13-instagram-lee-nk-detainees-2025 (diff) | ✅ 통과 | caption 139자, alt 수정 |

---

## 1. 리뷰 82 지적 반영 확인

### P1-1 · P2-1·2·3 — martial-law-commanders (새 id)
- **P1-1 실명 제거**
  - 본문 :90-92와 en :38-40을 '김 모 당시 … 군사경찰단장'·'김 전 단장'·'a … chief surnamed Kim'으로 바꿨다.
  - 소제목은 '군사경찰단장 등 8명 1심'으로 바꿨다.
  - 그 이름(한글·로마자)을 `content/`·`docs/`·`instructions/`·`history/` 전체에서 grep했다. **0건**이다.
- **P2-1 구형 날짜**
  - :89를 "10월 29일 공판에서 … 다시 사형을 구형(경향신문), 11월 5일 결심공판에서 … 선고기일"로 고쳤다. en :37도 같다.
  - 경향신문 11/5 원문 "지난달 29일 공판에서"와 일치한다.
- **P2-2 뉴시스 원 주소**
  - 새 주소: `newsis.com/view/NISX20260724_0003722772`. 직접 열어 확인했다.
    - og:title이 sources name과 같다.
    - published 2026-07-24 19:29.
  - 본문 :76의 인용 두 문장("저는 군인의 명예를 걸고 국회의원을 끌어내라, 봉쇄하라 지시 내린 적이 없다", "저는 제 허물을 전가하는 군인이 아니다")이 원문과 글자까지 같다.
  - 두 사람 모두 징역 30년 구형인 것도 원문과 같다.
- **P2-3 id**
  - 새 id는 `2026-11-16-instagram-…`이다.
  - **id 날짜도 전수 확인**했다. 원문 shortcode `DfyeemUBp18`을 직접 해석하면 2026-11-16 13:16:16 KST로, id 날짜·트리거 기록과 같다.
  - 병합분 `Dfo4xI3SYQS`는 2026-11-12 19:53 KST다. 본문 :92의 "릴스가 올라오기(11월 12일)"와 같다.
  - 옛 id(핸들이 든 이름)는 대상 23개 파일에서 0건이다.
  - attribution에는 원문 핸들이 남아 있다. 34-1 슈퍼바이저 결정대로라 문제없다.

### P2-4·5 — freedominnovation
- **P2-4**: '위원은 청구 대상 아님' 문장을 지웠다(ko :118, en :36). 출처는 "(한국일보·파이낸셜뉴스)"로 바꿨다.
- **P2-5**: 중앙일보 원 주소 `joongang.co.kr/article/25480826`으로 교체했다.
- P3-12 반영 확인: en "deputy special counsel"로 고쳤고, :120 마지막 문장을 둘로 나눴다.

### P2-6 — idontknowpolitics
- 출처를 채널A 공식 유튜브(`hTNfkwJGJ3w`)로 바꿨다. 직접 열어 확인했다.
  - 채널명 '채널A News', 게시 2018-02-04, 제목이 sources name과 같다.
  - 영상 설명에 리포트 전문이 있다.
- :70·en :23을 리포트 전문과 대조했다. 모두 일치한다.
  - "6대4"
  - 이인영 의원 "수정해 보자 이런 입장도 4쯤 … 6쪽의 입장은 … 현행대로"
  - "'자유'를 빼자는 의견에 40%가 동의했다는 뜻"(채널A의 풀이)
  - 추미애 대표 페이스북 "이의 없이 통과"
  - 자유한국당 대변인 비판
- "약 60%"라는 계산값은 사라졌다.

### P2-7 — issueradar
- sources :40을 `ytn.co.kr/_ln/0101_202611080540318405`로 바꿨다. name에서 '네이트 뉴스 게재'를 지웠다.
- 직접 열어 확인했다. og:title이 같고, 게재 시각은 2026-11-08 05:40이다.
- 본문은 바뀌지 않아 ko `updatedAt`(11-16)을 그대로 둔 것이 맞다.

### P2-8 — drumtong119
- 한민족센터 출처와 :83 '미 국무부 입장' 문장을 ko·en 모두에서 지웠다.
- 남은 비자 서술(:70-73, :79)은 경향신문 출처 범위 안이다.

---

## 2. 반영 과정에서 새로 생긴 문제

### P2-A `content/posts/2026-09-10-freedominnovation-nec-bill.md:118`, en `:36` — 갱신일과 내용이 어긋남
- 지금 문장: "서울중앙지법의 구속 전 피의자 심문은 11월 23일 열렸으며, 발부 여부는 **이 글 갱신 시점에 아직 보도되지 않았습니다**."
- 업로더 34가 이 게시물의 ko `updatedAt`을 **2026-12-01**로 올렸다. 그래서 이 문장은 "12월 1일 현재 미보도"로 읽힌다.
- 실제로는 이미 보도됐다. 한국일보 2026-11-24 05:00 「'개표상황표 위조 혐의' 선관위 직원 1명 구속… 7명 영장 기각」을 직접 열어 확인했다.
  - 23일 심문 뒤 7명은 "구속의 필요성 및 상당성을 인정하기 어렵다"는 이유로 기각됐다.
  - 개표상황표 위조·은닉 혐의를 받는 시·도선관위 직원 1명은 "증거인멸 염려"로 영장이 발부됐다.
  - 특검은 재청구 방침을 밝혔다.
- 수정안: 다음 한 문장으로 바꾸고, sources에 한국일보 2026-11-24(`hankookilbo.com/news/article/A2026112314580000482`)를 더한다.
  > 법원은 11월 23일 심문 뒤 7명의 영장을 기각하고, 개표상황표 위조·은닉 혐의를 받는 시·도선관위 직원 1명의 영장을 증거인멸 염려를 이유로 발부한 것으로 보도됨(한국일보). 특검은 재청구 방침을 밝힌 것으로 전해짐.
- en도 같은 내용으로 바꾼다.
- :120 "선거 결과가 바뀌었다는 발표나 판단은 보도되지 않았고"는 다시 확인해야 한다.
  - 검색 요약 가운데 "개표 결과가 실제 달라지게 한 혐의"라는 보도 표현이 있었다.
  - 원문은 열지 못했다.
  - 업로더가 구속 직원의 혐의를 다룬 원 기사를 열어 이 문장이 지금도 맞는지 확인하고, 필요하면 "특검은 … 혐의를 적용"처럼 혐의로만 적는다.

### P2-B `content/posts/2026-09-28-geonwoo-state-system-decade.md:65`, en `:29` — 배포 게시물의 링크가 미배포 게시물을 가리킴
- 링크 대상은 `/post/2026-11-21-instagram-nsl-repeal-bill-petition`이다. 이 파일은 저장소에 있지만 **git에 없다(미배포)**.
- validate는 로컬 파일만 보므로 통과한다.
- **리뷰 82 정정**: HEAD(f164ade)에 커밋된 geonwoo도 이미 미배포 게시물의 옛 id로 링크하고 있어, 지금 사이트에서 이 링크는 404다. 리뷰 82에서 이것을 보지 못했다.
- 수정안: geonwoo의 이번 diff는 **링크 대상 게시물(리뷰 83 대상)과 같은 커밋에 넣는다**. 그 게시물이 이번에 커밋되지 않으면 geonwoo diff도 보류한다.
  - 보류해도 현재 404는 남는다. 이 경우 링크 문장을 일시적으로 지우는 대안도 있다.

### 그 밖 확인 (문제 없음)
- en instagram-lee
  - imageCaption은 139자다.
  - alt는 'raising a hand as Lee speaks'다. 성별 없는 주어 원칙에 맞지만 조금 어색하다. 고칠 필요는 없다.
  - translatedAt은 12-01이다.
- 새 서술·번역 오류는 보지 못했다(martial-law :89 en :37, idontknowpolitics :70 en :23, freedominnovation en :35-38).
- id 날짜 전수 확인 결과:
  - 대상 중 id가 바뀐 것은 martial-law 1건뿐이다. 날짜가 같은 것도 위에서 확인했다.
  - 나머지 4건은 id가 그대로다.
- ko `updatedAt`과 en `translatedAt`: freedominnovation·idontknowpolitics·drumtong은 12-01이다. 내용이 바뀌었으니 맞다. 단 freedominnovation은 P2-A를 고친 뒤에야 내용과 맞는다.

### P3
- **P3-1** `docs/triggers/uploader-34-review-82-83-fixes-COMPLETE.md:55, :89`
  - 사람 이름처럼 읽히는 핸들 2종이 id 논의 문맥에 그대로 적혀 있다.
  - 34-1 결정의 취지("이름처럼 읽히는 핸들")에 맞추면 트리거에도 'cho-kuk·nsl-repeal 게시물의 원문 핸들'처럼 쓰는 편이 안전하다. 선택 사항이다.

---

## 3. 비공개 실명 grep
- 리뷰 82 P1-1 인물의 이름(한글·로마자)은 `content/`·`docs/`·`instructions/`·`history/` 전체에서 0건이다.
- 대상 게시물에 나오는 실명은 모두 공인이다: 국회의원·장관·장성급(이진우·여인형 등)·전 대통령·자유한국당 대변인(당시 의원).
- 비공인 정당 직위자 실명은 없다.

## 4. validate·저장소 독립
- `npm run validate:content`: **R=0**, 경고 22건(업로더 34 기록과 같음). 새 경고 0, 대상 id 경고 0.
- grep 대상 23개 파일
  - 게시물 ko·en 14개
  - 관련 트리거 9개: poster martial-law, merge siryu.mag·fwing2025·shine_freedom1994·got_dem_catch·real_news_rn·eric.kim.official, poster instagram-lee, uploader-34
- grep 결과
  - pre-commit 패턴 0
  - 옛 id(moved-ids + 바뀐 옛 id 2개) 0
  - 홈·임시 절대경로 0
  - 포털·재게재 주소(daum·nate·naver·koreancenter·supple) 0
  - 사진 저작자 이름 0

---

## 커밋 가능 id
- `2026-11-16-instagram-martial-law-commanders-testimony`
- `2026-07-04-idontknowpolitics-2018-freedom-deletion`
- `2026-09-28-drumtong119-jinsungjoon-nsl-past`
- `2026-10-05-issueradar-nsc-cyber-sanctions-clash`(ko만 바뀜)
- `2026-11-13-instagram-lee-nk-detainees-2025`(en만 바뀜)

## 추가 수정 필요 id
- `2026-09-10-freedominnovation-nec-bill`: P2-A. 고친 뒤 슈퍼바이저 diff 확인으로 충분하다.
- `2026-09-28-geonwoo-state-system-decade`: P2-B. 내용 수정이 아니라 **커밋 순서** 조건이다. 링크 대상 nsl-repeal 게시물과 함께 커밋한다.

## 커밋 경로 (커밋 가능분)
- 게시물
  - `content/posts/2026-11-16-instagram-martial-law-commanders-testimony.md`
  - `content/posts-en/2026-11-16-instagram-martial-law-commanders-testimony.md`
  - `content/posts/2026-07-04-idontknowpolitics-2018-freedom-deletion.md`
  - `content/posts-en/2026-07-04-idontknowpolitics-2018-freedom-deletion.md`
  - `content/posts/2026-09-28-drumtong119-jinsungjoon-nsl-past.md`
  - `content/posts-en/2026-09-28-drumtong119-jinsungjoon-nsl-past.md`
  - `content/posts/2026-10-05-issueradar-nsc-cyber-sanctions-clash.md`
  - `content/posts-en/2026-11-13-instagram-lee-nk-detainees-2025.md`
- 관련 트리거
  - `docs/triggers/poster-2026-11-16-instagram-martial-law-commanders-testimony-COMPLETE.md`
  - `docs/triggers/poster-merge-siryu.mag-Dfo4xI3SYQS-COMPLETE.md`
  - `docs/triggers/poster-merge-shine_freedom1994-DgCVy6zmZDW-COMPLETE.md`
  - `docs/triggers/poster-merge-got_dem_catch-DfEk_tVT8oL-COMPLETE.md`
  - `docs/triggers/poster-merge-real_news_rn-DfWtkF8P5tx-COMPLETE.md`
  - `docs/triggers/poster-2026-11-13-instagram-lee-nk-detainees-2025-COMPLETE.md`
- P2-A를 고친 뒤 함께 넣을 것
  - `content/posts/2026-09-10-freedominnovation-nec-bill.md`
  - `content/posts-en/2026-09-10-freedominnovation-nec-bill.md`
  - `docs/triggers/poster-merge-fwing2025-DfTg_EiMrN7-COMPLETE.md`
- 리뷰 83 nsl-repeal 게시물과 함께 넣을 것
  - `content/posts/2026-09-28-geonwoo-state-system-decade.md`
  - `content/posts-en/2026-09-28-geonwoo-state-system-decade.md`
- 공통
  - `docs/triggers/uploader-34-review-82-83-fixes-COMPLETE.md`: 리뷰 83 재검토 결과와 함께 넣는다.
  - `docs/triggers/reviewer-84-uploader-34-recheck-82-COMPLETE.md`
  - `instructions/reviewer/processed/84-uploader-34-recheck-82.md`
