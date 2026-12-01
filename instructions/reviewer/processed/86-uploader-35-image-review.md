# 리뷰 86 — 업로더 35(11월 게시물 이미지 5건) + 새 게시물 1건 검토

담당: 반공-리뷰어 · 빌드 없음(`npm run validate:content`만 허용) · 수정·커밋 금지

## 근거
- `docs/triggers/uploader-35-november-posts-image-search-COMPLETE.md`, `docs/triggers/poster-2026-11-30-instagram-upside-down-taegukgi-meaning-COMPLETE.md`
- 기준: `docs/poster/guide.md` §4-1(첫 줄 "이미지 찾기 필수" 2026-12-02 추가 포함), `planning/card-image-policy.md` §3·§4.5, PRD §6③

## 대상
1. 이미지 추가 5건(ko·en diff): 2026-11-21-instagram-nsl-repeal-bill-petition · 2026-11-23-geonwoovibes-kimyoungjoo-dp-exit-2024 · 2026-11-27-pointofissue-foreigner-political-activity-unconformity (B) / 2026-11-16-instagram-martial-law-commanders-testimony · 2026-11-20-hotnews24-chief-justice-impeachment-taskforce (A-2, `public/images/{id}/`)
   - og:image·원 페이지를 직접 열어: 같은 일정(4a)·얼굴 원경(측정값 재측정)·워터마크·사진 설명·caption 형식(§3.6·법원 13줄)·영어 caption 160자·A-2 라이선스 원 페이지·반복/인접 5칸/대상별 원본 수·EXIF 개인정보 필드.
2. 비움 21건: 표본이 아니라 **전수**로 트리거의 단계별 불가 사유가 그럴듯한지 확인하고, 놓친 B 후보(sources[] og:image)가 있으면 적는다.
3. 새 게시물 2026-11-30-instagram-upside-down-taegukgi-meaning(ko·en 전문): 사실 대조·실명 규칙·이미지(B)·id 날짜=원문 게시일·이름형 핸들 아님·영어본.
4. validate R=0·새 경고 0, 저장소 독립·옛 id·저작자 이름 grep 0.

## 🔴 금지
- 파일 수정, git 쓰기, 빌드. 트리거에 비공개 실명·저작자 이름·옛 id·다른 서비스명·계정·홈 경로를 쓰지 않는다.

## 산출물
- 🔴 **완료 트리거 생성 필수**: `docs/triggers/reviewer-86-uploader-35-image-review-COMPLETE.md` — 판정, P 목록(파일:줄·수정안), 놓친 후보 목록, 커밋 가능 경로 목록. 끝나면 오더를 processed/로 옮긴다.
