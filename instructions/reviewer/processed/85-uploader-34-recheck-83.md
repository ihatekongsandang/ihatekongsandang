# 리뷰 85 — 업로더 34·34-1 반영분 재검토 (리뷰 83 대상)

담당: 반공-리뷰어 · 빌드 없음(`npm run validate:content`만 허용) · 수정·커밋 금지

## 근거
- 리뷰 83 트리거: `docs/triggers/reviewer-83-*-COMPLETE.md` (지적 원문)
- 업로더 반영 트리거: `docs/triggers/uploader-34-review-82-83-fixes-COMPLETE.md` (34·34-1 절)
- 기준: `docs/poster/guide.md`, `planning/card-image-policy.md`, PRD §6③·§5.4

## 대상 (ko `content/posts/{id}.md` · en `content/posts-en/{id}.md`, id는 업로더 34에서 바뀐 새 id)
- 2026-11-01-pochack-household-register-100-chinese-claim
- 2026-11-17-rekor-choigyojin-nk-visits-2025
- 2026-11-18-instagram-cho-kuk-japan-entry-nsl-record
- 2026-11-20-bridgeissue-martial-law-poll-645
- 2026-11-20-hotnews24-chief-justice-impeachment-taskforce
- 2026-11-20-realnewsrn-songdo-chinese-tourists-march
- 2026-11-21-drivingolddaddy-suneung-china-ai-cheating
- 2026-11-21-facteye-lee-daejangdong-5500-rebuttal
- 2026-11-21-instagram-nsl-repeal-bill-petition
- 2026-11-22-ansanheart-kimminseok-jbnu-student-question
- 2026-11-23-elegantkorea-hongikpyo-unification-nominee
- 2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024
- 2026-11-25-nospin-china-group-visa-free-extension-2027
- 2026-11-25-threads-ahncheolsoo-kanggeumsil-china-spy-remark
- 2026-11-25-wikipost-china-multiple-visa-100-million-claim
- 2026-11-27-pointofissue-foreigner-political-activity-unconformity

## 점검
1. 리뷰 83의 P1·P2(그리고 업로더 34가 반영했다고 적은 P3)가 실제로 바르게 반영됐는지. 새로 바꾼 출처 주소는 직접 열어 인용·수치 대조.
2. 반영 과정에서 새로 생긴 문제(새 서술·번역 오류·깨진 상호 링크·id와 원문 게시일 불일치·이름형 핸들 id)가 없는지. id 날짜는 트리거의 원문 게시 시각 근거를 표본이 아니라 전수 확인.
3. 비공개 실명(피고인 비공인·비공인 정당 직위자)이 게시물·관련 트리거 어디에도 남지 않았는지 grep.
4. validate R=0·새 경고 0, 저장소 독립·옛 id·다른 서비스명·계정·홈 경로 grep 0(대상 게시물과 관련 트리거).

## 🔴 금지
- 파일 수정, git 쓰기, 빌드. 트리거에 비공개 실명·저작자 이름·옛 id·다른 서비스명·계정·홈 경로를 쓰지 않는다.

## 산출물
- 🔴 **완료 트리거 생성 필수**: `docs/triggers/reviewer-85-uploader-34-recheck-83-COMPLETE.md` — 게시물별 판정, 남은 P(파일:줄·수정안), "커밋 가능 id"와 "추가 수정 필요 id", 커밋 경로 목록(게시물·관련 poster/merge/hold 트리거 포함). 끝나면 오더를 processed/로 옮긴다.
