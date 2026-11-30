# 리뷰 82 — 미커밋 게시 산출물 묶음 A 검토 (2026-11-10~11-28 게시 담당분)

담당: 반공-리뷰어 · 빌드 없음(`npm run validate:content`만 허용) · 수정·커밋 금지

## 배경
마지막 배포 커밋 9b76471(2026-11-13) 이후 업로더가 사용자 URL로 처리한 게시 산출물이 커밋되지 않은 채 쌓여 있다. 두 리뷰어가 나눠 본다(리뷰 82·83). 통과분만 슈퍼바이저가 커밋한다.

## 대상 게시물 (16건 — ko `content/posts/{id}.md`, en `content/posts-en/{id}.md`)
- 2026-07-04-idontknowpolitics-2018-freedom-deletion
- 2026-09-10-freedominnovation-nec-bill
- 2026-09-16-pickmag-china-visa-free-petition
- 2026-09-28-drumtong119-jinsungjoon-nsl-past
- 2026-09-28-firstincome-kctu-spy-case-summary
- 2026-09-28-geonwoo-state-system-decade
- 2026-09-30-hagonolza-lee-case-dismissal-two-routes
- 2026-10-05-issueradar-nsc-cyber-sanctions-clash
- 2026-10-09-gotdemcatch-lee-five-trials-suspended
- 2026-10-14-wikipost-dp-shincheonji-members
- 2026-11-10-attendkdz-police-university-abolition-review
- 2026-11-13-instagram-lee-nk-detainees-2025
- 2026-11-14-focusonemag-opcon-usfk-csis
- 2026-11-15-3gnrright-nov7-rally-media
- 2026-11-16-chanhyeokgim-martial-law-commanders-testimony
- 2026-11-20-kimmeengeon-martial-law-not-insurrection

- 기존 게시물 수정분(병합)은 `git diff -- content/posts/{id}.md content/posts-en/{id}.md`로 바뀐 부분만 본다. 근거는 `docs/triggers/poster-merge-*`·`poster-*-merge-*` 중 해당 트리거.
- 새 게시물은 `docs/triggers/poster-{id}-COMPLETE.md`가 근거다.
- 기준: `docs/poster/guide.md` 전체, `planning/card-image-policy.md` §3·§4.5, `content/README.md`, PRD §6③(실명 예외 4종)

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
- 🔴 **완료 트리거 생성 필수**: `docs/triggers/reviewer-82-poster-backlog-A-review-COMPLETE.md` — 게시물별 판정(통과/P1/P2/P3) 표, P 목록 파일:줄·수정안, "그대로 커밋 가능한 id 목록"과 "수정 후 재검토 필요 id 목록"을 따로. 끝나면 오더를 processed/로 옮긴다.
