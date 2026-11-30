# 업로더 34 — 리뷰 82·83 지적 반영 (미커밋 게시물 21건)

담당: 반공-업로더 · 빌드 없음(`npm run validate:content`만) · 커밋·푸시·pull 금지

## 배경
리뷰 82 통과 11건은 커밋 f164ade로 배포했다. 남은 21건(리뷰 82 재검토 5건 + 리뷰 83 대상 16건)은 아래를 반영한 뒤 재검토한다.
- 근거: `docs/triggers/reviewer-82-poster-backlog-A-review-COMPLETE.md`, `docs/triggers/reviewer-83-poster-backlog-B-review-COMPLETE.md` (파일:줄·수정안이 있다. 먼저 전부 읽는다)

## 할 일
1. **P1·P2 전부 반영** (리뷰 82 P1-1·P2-1~8, 리뷰 83 P1-1·P2-1~8)
   - 피고인인 비공인 실명 → 게시물 전체(제목·요약·본문·en·트리거)에서 이니셜. 트리거·기록에도 이름을 남기지 않는다.
   - 포털·집계 사이트 주소 → 원 매체 주소로. 못 찾으면 그 출처와 그 출처에만 기댄 문장을 뺀다(PRD §5.4).
   - 출처에 없는 서술·수치 → 출처대로 고치거나 지운다.
   - 리뷰 82 P2-3: chanhyeokgim id를 `2026-11-16-instagram-martial-law-commanders-testimony`로(관련 트리거 id 표기 포함).
2. **id 날짜(리뷰 83 P3-1, 슈퍼바이저 결정: 고친다)**: guide §4대로 id 날짜 = 원문 게시일(KST). 리뷰 83 대상 16건과 리뷰 82 재검토 대상 중 새 게시물 전부를 원문 게시일과 대조해 다르면 id·파일명(ko·en)·트리거 파일명·상호 링크(이미 배포된 게시물이 링크하면 그것도)를 함께 바꾼다. 아직 미배포라 moved-ids 등록은 하지 않는다. 판단 근거(원문 게시 시각)를 트리거에 적는다.
3. **P3 중 반영할 것**: 리뷰 83 P3-3(realnewsrn en description 149자안), 인용 문구 원문대로(bridgeissue·nospin), 출처 귀속 오류(nsl-repeal 71줄·wikipost), geonwoovibes "당시 국회부의장", 리뷰 82의 instagram-lee en caption 160자 이하는 이미 배포됐으니 이번에 함께 고친다(배포된 id라 id는 그대로). 나머지 P3는 선택.
4. `npm run validate:content` R=0·새 경고 0.
5. 저장소 독립·민감정보 grep(바꾼 파일 전체).

## 🔴 금지
- 커밋·푸시·pull, 빌드, 이미지 규칙을 맞추려고 본문을 바꾸는 것. 트리거·기록에 비공개 실명·저작자 이름·다른 서비스명·계정·홈 경로를 쓰지 않는다. 옛 id 문자열은 트리거에 쓰지 않는다(바뀐 id는 새 id만).

## 산출물
- 🔴 **완료 트리거 생성 필수**: `docs/triggers/uploader-34-review-82-83-fixes-COMPLETE.md` — P 항목별 처리(파일:줄), id 변경 표(새 id만, 원문 게시 시각 근거), validate 결과, 바뀐 파일 경로 전체 목록. 끝나면 오더를 processed/로 옮기고 반공-슈퍼바이저에 SendMessage.
