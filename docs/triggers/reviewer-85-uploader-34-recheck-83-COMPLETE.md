# reviewer-85 — 업로더 34·34-1 반영분 재검토 (리뷰 83 대상 16건) — COMPLETE

- 담당: 리뷰어 (Opus 5.5) · 실제 모델 ID `claude-opus-5-5` · 2026-12-01 · 하위 에이전트
- 한 일: 검토만 했다. 파일 수정·git 쓰기·빌드는 하지 않았고 `validate:content`만 실행했다.
- 오더: `instructions/reviewer/processed/85-uploader-34-recheck-83.md`(이동)
- 근거: 리뷰 83 트리거, `docs/triggers/uploader-34-review-82-83-fixes-COMPLETE.md`(34·34-1 절), guide·정책·PRD §5.4·§6③
- 방법:
  - 새로 바꾼 출처 주소 8개와 다시 고친 인용의 원문 4개를 직접 받아 대조했다(저장소 밖 scratch).
  - 16건의 원문 shortcode는 모두 게시 시각으로 풀어 id 날짜와 대조했다(표본 아님).

## 판정: ✅ **통과** — P1 0 · P2 0 · P3 2(선택)
- 리뷰 83의 P1 1건·P2 8건과 업로더가 반영했다고 적은 P3 6건이 모두 바르게 반영됐다.
- 반영 과정에서 새 서술 오류·번역 오류·깨진 링크·id 불일치·비공개 실명은 생기지 않았다.
- **16건 모두 커밋 가능**하다. 추가 수정이 필요한 id는 없다.

## 1. 리뷰 83 지적 반영 확인
| 항목 | 위치(새 id) | 확인 |
|---|---|---|
| P1-1 피고인 비공인 실명 | `2026-11-21-facteye-…` ko `:3`·`:4`·`:46`·`:47`, en `:3`·`:22`·`:23`, poster 트리거 | ✅ ko "정 모 변호사"·"정 변호사", en "a lawyer surnamed Jeong". 리뷰 82 반영분과 같은 "성+모" 형식이고, 성명 전체는 게시물·트리거·저장소 어디에도 없다(grep 0) |
| P2-1 포털 2건 | facteye `sources` | ✅ 조세일보 `joseilbo.com/…/20261121580138.html`(2026-11-21T06:18): X 글 인용, "저희도 대장동 사업이 잘 된 것임을 안다. 그러나 우리는 우리의 할 일이 있…", 징역 6년·벌금 38억원·추징금 37억2200만원이 원문과 일치. JTBC `news.jtbc.co.kr/article/NB12329141`(2026-11-20T22:27): X 글 원문 "…어찌 되는 겁니까?", "대장동 검사도 인정한 이재명", "그러나 우리는 우리의 할 일이 있다"가 원문과 일치 |
| P2-2 비공인 정당 직위자 실명 | `2026-11-20-hotnews24-…` ko `:48`, en `:20` | ✅ "민주파출소장 등" / "the head of the party's 'Democracy Police Box' committee". "lawyer" 오역 삭제 |
| P2-3 포털 2건 | hotnews24 `sources` | ✅ 아시아경제 `view.asiae.co.kr/article/2026112010261557061`: "민주당 최고위원회는 조희대 대법원장 탄핵을 결정했다", "…완전히 잘못된 반역사적 결정" 일치. 파이낸셜뉴스 `fnnews.com/news/202611201246224079`: 위원 명단·"다른 정당과는 논의된 것이 없고 민주당 차원에서 구성했다" 일치. 본문 인용도 원문 구절로 맞췄음 |
| P2-4 수치 불일치 | `2026-11-21-instagram-nsl-repeal-…` ko `:66`, en `:23`, `sources` `:27` | ✅ "하루 만에 1만6천 건이 넘는 반대 의견" = 뉴데일리 원문 "하루 만에 1만6000건이 넘는 반대 의견". `name`도 실제 제목과 같음 |
| P2-5 다음 게재·매체명 누락 | `2026-11-23-geonwoovibes-…` `sources` | ✅ 서울신문 2024-03-04 원 기사(입당식, "4일 … 국민의힘 입당식에서 입당 소감") |
| P2-6 출처에 없는 '출마' | geonwoovibes ko `:52`, en `:22` | ✅ "후보로 등록한 것으로 보도됨(데일리안)". 데일리안 2024-03-21 원문 "영등포갑 후보등록 완료 … 김영주 국민의힘 후보"와 일치 |
| P2-7 집계 사이트 | `2026-11-25-threads-…` `sources` | ✅ 머니투데이 원 주소. "단 하나의 근거도 없다", "그럼 한 전 총리도 간첩이냐", CBS 라디오(전날 저녁) 일치 |
| P2-8 포털 1건 | `2026-11-25-nospin-…` `sources` | ✅ 이데일리 원 주소(2026-11-26T08:57). 2027-12-31 연장·주칭다오 총영사관 24일 공지 일치 |
| P3-2 | `2026-11-20-bridgeissue-…` ko `:40`, en `:22` | ✅ '윤 대통령이 내란죄를 범했다' 주장에 76.0%가 "공감" = 스트레이트뉴스 원문 |
| P3-3 | realnewsrn en description | ✅ 157자(160 이내). validate 경고 해소 |
| P3-4 | nospin ko `:51` | ✅ "전혀 검토한 바 없음" = 법무부 알림 원문 구절 |
| P3-5 | nsl-repeal ko `:71` | ✅ (문화일보·시대) |
| P3-6 | geonwoovibes 제목·요약·en | ✅ "당시 국회부의장"·"then-Deputy Speaker". 뉴데일리 원문 "저는 친명도 아니고 반명도 아니다" 인용 일치, '중간'은 캡션 요약으로 처리 |
| P3-8 | wikipost | ✅ (뉴시스·JIBS) |

- 반영하지 않은 리뷰 83 P3-7(연합뉴스 한민족센터 주소)은 선택 항목이라 그대로다. 판정에 영향은 없다.

## 2. id 변경 전수 확인 (16건)
- 방법:
  - `sourceUrl`의 shortcode를 base64 숫자로 바꾸고, 상위 비트의 밀리초 값을 KST로 환산했다(인스타그램 13건·스레드 1건, 같은 방식).
  - 그 값을 id 날짜와 대조하고, 업로더 트리거 표의 시각과도 대조했다.
- 결과: **16/16 일치**. 시각까지 업로더 표와 같다.
  - pochack 11-01 23:18
  - rekor 11-17 23:40
  - cho-kuk 11-18 03:05
  - bridgeissue 11-20 15:52 · hotnews24 11-20 17:33 · realnewsrn 11-20 11:45
  - drivingolddaddy 11-21 17:02 · facteye 11-21 16:05 · nsl-repeal 11-21 20:09
  - ansanheart 11-22 21:09
  - elegantkorea 11-23 19:49 · geonwoovibes 11-23 05:03
  - nospin 11-25 17:38 · threads 11-25 18:23 · wikipost 11-25 10:50
  - pointofissue 11-27 11:06
- 본문 서두에 적은 원문 날짜(ko "원문은 …일 올라왔"·en "posted on …")도 14건에서 id와 같다. elegantkorea·pointofissue ko 본문에는 해당 문장이 없다.
- `publishedAt`(사이트 게시일)은 바꾸지 않았다. 기존 관행(id 날짜 ≠ `publishedAt` 허용)과 같다.
- 16건 모두 ko·en frontmatter `id`·파일명·poster 트리거 파일명·본문의 id가 서로 일치한다.
- 이름형 핸들 id(34-1):
  - `2026-11-18-instagram-…`·`2026-11-21-instagram-…`·`2026-11-25-threads-…`로 바뀌었다.
  - `attribution`의 원문 핸들은 그대로다(출처 표기라 맞다).
  - 남은 id의 인물 이름(kimminseok·hongikpyo·choigyojin·kimyoungjoo·ahncheolsoo·kanggeumsil·cho-kuk)은 모두 공인이라 guide §4 금지 대상이 아니다.

## 3. 상호 링크·옛 id
- 옛 id 16개(리뷰 83 시점 13개 + 34-1 중간 id 3개)를 grep했다. 대상: `content/` 전체, `docs/triggers/` 전체(리뷰 83·85·업로더 34 기록 제외), `docs/supervisor/` → **0건**.
- 옛 id 파일도 남아 있지 않다.
- 대상 16건의 `/post/` 링크가 깨진 곳은 0이다. 저장소 전체 `/post/` 링크도 실제 파일 또는 moved-ids로 모두 해소된다.
- 배포된 `2026-09-28-geonwoo-state-system-decade` ko·en은 nsl-repeal 링크 1줄만 바뀌었다(diff 각 ±1).
  - 지금 배포본은 커밋된 적 없는 옛 id를 가리켜 깨진 링크 상태다. **nsl-repeal과 같은 커밋에 넣어야** 고쳐진다(P3-1).

## 4. 비공개 실명 grep
- 리뷰 83이 지적한 두 사람의 성명(한글·로마자 표기 변형 포함)을 grep했다. 대상: `content/` 전체, `docs/triggers/` 전체, `docs/supervisor/` 전체, `instructions/` 전체.
- 결과는 **0건**이다. 이 트리거·리뷰 83 트리거에도 없다. 로마자 검색에서 걸린 1건은 다른 공인(이미 배포된 게시물의 현직 의원)의 이름으로, 오탐이다.

## 5. validate·저장소 독립
- `npm run validate:content`: **R=0**, 실패 0, 경고 **22건**(전부 기존 배포분 description 길이)이다.
- 대상 16건의 경고는 0이다(새 경고 0). 검사 464건(ko 232·en 232)이다.
- grep 대상 108파일:
  - 대상 ko·en 32
  - poster 트리거 16
  - `poster-merge-*`·`poster-hold-*` 전체 56
  - held-recheck
  - 배포 게시물 ko·en 2
  - 업로더 34 트리거
- 다음 패턴으로 확인했다:
  - pre-commit 패턴(다른 서비스명·계정·홈 경로)
  - 임시 절대경로 접두
  - 개인 메일 도메인
  - 포털·집계 주소(nate·다음·서플)
- 결과는 모두 **0건**이다. 사진 저작자 이름은 이미지가 없어 해당 없다.

## 남은 P (선택)
- **P3-1 커밋 묶음 주의**: 배포된 `2026-09-28-geonwoo-state-system-decade` ko·en 링크 수정은 `2026-11-21-instagram-nsl-repeal-bill-petition`과 **같은 커밋**에 넣는다. 따로 넣으면 다시 깨진 링크가 생긴다.
  - 같은 이유로 상호 링크 쌍도 함께 커밋한다: cho-kuk ↔ nsl-repeal, nsl-repeal → threads, wikipost ↔ nospin.
- **P3-2 `docs/supervisor/drafts/2026-09-28-held-recheck.md`**: diff가 +193줄로, 이번 id 표기 수정 외에 여러 세션의 보류·병합 블록이 함께 쌓여 있다.
  - 이번 리뷰는 그중 대상 id 표기와 grep(비공개 실명·옛 id·저장소 독립 0)만 확인했다.
  - 커밋할지는 슈퍼바이저가 리뷰 82 범위와 함께 판단한다.
  - 업로더 트리거가 적은 34줄의 moved-ids 항목(예전 기록)은 이번 범위 밖이다.

## 커밋 가능 id (16건 전부)
- `2026-11-01-pochack-household-register-100-chinese-claim`
- `2026-11-17-rekor-choigyojin-nk-visits-2025`
- `2026-11-18-instagram-cho-kuk-japan-entry-nsl-record`
- `2026-11-20-bridgeissue-martial-law-poll-645`
- `2026-11-20-hotnews24-chief-justice-impeachment-taskforce`
- `2026-11-20-realnewsrn-songdo-chinese-tourists-march`
- `2026-11-21-drivingolddaddy-suneung-china-ai-cheating`
- `2026-11-21-facteye-lee-daejangdong-5500-rebuttal`
- `2026-11-21-instagram-nsl-repeal-bill-petition`
- `2026-11-22-ansanheart-kimminseok-jbnu-student-question`
- `2026-11-23-elegantkorea-hongikpyo-unification-nominee`
- `2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024`
- `2026-11-25-nospin-china-group-visa-free-extension-2027`
- `2026-11-25-threads-ahncheolsoo-kanggeumsil-china-spy-remark`
- `2026-11-25-wikipost-china-multiple-visa-100-million-claim`
- `2026-11-27-pointofissue-foreigner-political-activity-unconformity`

## 추가 수정 필요 id
- 없음.

## 커밋 경로
- 게시물: 위 16개 id 각각 `content/posts/{id}.md` · `content/posts-en/{id}.md`
- poster 트리거: 위 16개 id 각각 `docs/triggers/poster-{id}-COMPLETE.md`
- 관련 merge·hold 트리거(nsl-repeal·pointofissue id 표기):
  - `docs/triggers/poster-merge-wend.mag-DgKD7tSx0Vs-COMPLETE.md`
  - `docs/triggers/poster-merge-hotnews24_today-DgHkcFyAZDr-COMPLETE.md`
  - `docs/triggers/poster-hold-lim_resident-DgKBxnRE2fK-COMPLETE.md`
  - `docs/triggers/poster-hold-o_oye_j-DgPq24YktfS-COMPLETE.md`
- 링크 수정(같은 커밋 필수 — P3-1): `content/posts/2026-09-28-geonwoo-state-system-decade.md` · `content/posts-en/2026-09-28-geonwoo-state-system-decade.md`
- 기록:
  - `docs/triggers/uploader-34-review-82-83-fixes-COMPLETE.md`
  - `instructions/uploader/processed/34-review-82-83-fixes.md`
  - `docs/triggers/reviewer-85-uploader-34-recheck-83-COMPLETE.md`
  - `instructions/reviewer/processed/85-uploader-34-recheck-83.md`
- 슈퍼바이저 판단(P3-2): `docs/supervisor/drafts/2026-09-28-held-recheck.md`
- 이 리뷰 범위 밖(리뷰 82 재검토 쪽에서 판단):
  - 리뷰 82 대상의 기존 게시물 `M` 파일들(freedominnovation·idontknowpolitics·drumtong119·issueradar·instagram-lee en)
  - `2026-11-16-instagram-martial-law-commanders-testimony`
  - 그 밖의 merge·hold 트리거, `docs/supervisor/drafts/2026-09-28-geonwoo-kimminseok-daerim-HOLD.md`
  - `attendkdz`·tester-01 관련 파일, `docs/tools/planner-07/…`, `history/*`
