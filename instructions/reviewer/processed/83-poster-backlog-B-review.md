# 리뷰 83 — 미커밋 게시 산출물 묶음 B 검토 (2026-11-10~11-28 게시 담당분)

담당: 반공-리뷰어 · 빌드 없음(`npm run validate:content`만 허용) · 수정·커밋 금지

## 배경
마지막 배포 커밋 9b76471(2026-11-13) 이후 업로더가 사용자 URL로 처리한 게시 산출물이 커밋되지 않은 채 쌓여 있다. 두 리뷰어가 나눠 본다(리뷰 82·83). 통과분만 슈퍼바이저가 커밋한다.

## 대상 게시물 (16건 — ko `content/posts/{id}.md`, en `content/posts-en/{id}.md`)
- 2026-11-21-bridgeissue-martial-law-poll-645
- 2026-11-21-facteye-lee-daejangdong-5500-rebuttal
- 2026-11-21-hotnews24-chief-justice-impeachment-taskforce
- 2026-11-21-realnewsrn-songdo-chinese-tourists-march
- 2026-11-22-drivingolddaddy-suneung-china-ai-cheating
- 2026-11-22-jinkyeongkim-cho-kuk-japan-entry-nsl-record
- 2026-11-22-jinkyeongkim-nsl-repeal-bill-petition
- 2026-11-23-ansanheart-kimminseok-jbnu-student-question
- 2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024
- 2026-11-24-elegantkorea-hongikpyo-unification-nominee
- 2026-11-24-pochack-household-register-100-chinese-claim
- 2026-11-24-rekor-choigyojin-nk-visits-2025
- 2026-11-25-wikipost-china-multiple-visa-100-million-claim
- 2026-11-26-dexterlee-ahncheolsoo-kanggeumsil-china-spy-remark
- 2026-11-26-nospin-china-group-visa-free-extension-2027
- 2026-11-28-pointofissue-foreigner-political-activity-unconformity

- 기존 게시물 수정분(병합)은 `git diff -- content/posts/{id}.md content/posts-en/{id}.md`로 바뀐 부분만 본다. 근거는 `docs/triggers/poster-merge-*`·`poster-*-merge-*` 중 해당 트리거.
- 새 게시물은 `docs/triggers/poster-{id}-COMPLETE.md`가 근거다.
- 기준: `docs/poster/guide.md` 전체, `planning/card-image-policy.md` §3·§4.5, `content/README.md`, PRD §6③(실명 예외 4종)
- 추가: 미추적 `docs/triggers/poster-hold-*`(40건)·`poster-merge-*`(16건) 트리거 전체에 대해 7번 grep만 한다(내용 판단 불필요).

## 점검 (게시물마다)
1. **사실 대조**: 본문 인용·날짜·수치·발언자·직함을 트리거에 적힌 출처 원문과 직접 열어 대조한다. 과장·단정·출처에 없는 서술이 없는지.
2. **실명 규칙**: 공인 범위(정책 §3.1)·실명 예외 4종 조건, 피의자·피고인 서술 시 이니셜, 비공인 실명 없음.
3. **이미지**(있을 때): 라이선스 원 페이지·hotlink 200, 얼굴 규칙(원경 기준), caption 형식, A-2 재사용·인접 5칸·연작 상한, §4.5-3a~3e.
4. **영어본**: 번역 정확성, caption 160자.
5. **병합**: 병합 대상이 같은 사안이 맞는지, 기존 서술과 충돌 없는지, updatedAt.
6. `npm run validate:content` R=0·새 경고 0 (전체 기준 결과와 경고 수 기록).
7. 저장소 독립·민감정보 grep(대상 게시물과 그 트리거): 다른 서비스명·계정·홈 절대경로·옛 id·저작자 이름 없음.

## 🔴 금지
- 파일 수정, git 쓰기, 빌드. 트리거에 저작자 이름·비공개 실명·옛 id·다른 서비스명·계정·홈 경로를 쓰지 않는다.

## 산출물
- 🔴 **완료 트리거 생성 필수**: `docs/triggers/reviewer-83-poster-backlog-B-review-COMPLETE.md` — 게시물별 판정(통과/P1/P2/P3) 표, P 목록 파일:줄·수정안, "그대로 커밋 가능한 id 목록"과 "수정 후 재검토 필요 id 목록"을 따로. 끝나면 오더를 processed/로 옮긴다.
