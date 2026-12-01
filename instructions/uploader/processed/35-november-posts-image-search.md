# 업로더 35 — 11월 게시물 이미지 찾기 (이미지 없는 26건)

담당: 반공-업로더 · 빌드 없음(`npm run validate:content`만) · 커밋·푸시·pull 금지

## 배경
사용자 지시(2026-12-02 "권장대로"): 피드 맨 위(11월 게시물)가 대부분 이미지 없는 대체 카드다. 11월 게시물 31건 중 26건이 이미지가 없다. 새 규칙 `docs/poster/guide.md` §4-1 첫 줄 "이미지 찾기 필수"를 이 26건에 소급 적용한다.

## 대상 (ko `content/posts/{id}.md` · en `content/posts-en/{id}.md`)
- 2026-11-01-eodguri-war-term-extension-claim
- 2026-11-01-pochack-household-register-100-chinese-claim
- 2026-11-03-happenbosu-lee-kimilsung-remark-2024
- 2026-11-03-wikipost-marine-officer-kimjongun-photo
- 2026-11-08-politicscrush-daejinyeon-kimjongun-welcome-2019
- 2026-11-08-tessa-gop-fence-animal-judgment
- 2026-11-10-attendkdz-police-university-abolition-review
- 2026-11-14-focusonemag-opcon-usfk-csis
- 2026-11-15-3gnrright-nov7-rally-media
- 2026-11-16-instagram-martial-law-commanders-testimony
- 2026-11-17-rekor-choigyojin-nk-visits-2025
- 2026-11-18-instagram-cho-kuk-japan-entry-nsl-record
- 2026-11-20-bridgeissue-martial-law-poll-645
- 2026-11-20-hotnews24-chief-justice-impeachment-taskforce
- 2026-11-20-kimmeengeon-martial-law-not-insurrection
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

## 할 일 (건마다)
1. §4-1 순서대로 **A → B → A-2** 세 단계를 모두 시도한다.
   - B: `sources[]`의 언론 기사 og:image를 **모두** 직접 열어 본다(얼굴·워터마크·자막·반복 한도·4a 판정). 사진만을 위해 출처를 더하지 않는다.
   - A-2: 같은 장소·기관·장비, 주제 담당 기관 청사(A-2 확대 15·16줄), 장소 확인 출처(10줄), 구역·지점(12·17줄), 법원(13줄), 반복·연작 한도(5·13·18줄).
2. 쓸 수 있으면 image 블록·영어본 imageCaption을 넣는다(정책 §3.6 문구, caption 160자). 이미지 규칙을 맞추려고 본문을 바꾸지 않는다.
3. 못 쓰면 비우고 단계별 불가 사유를 적는다. 이미 리뷰에서 이미지 불가로 판정된 건(예: tessa 지점 게시물)은 그 판정을 유지하되 새 후보가 있으면 적는다.
4. `npm run validate:content` R=0·새 경고 0. 사진을 내려받는 A-2는 EXIF 개인정보 필드 제거(픽셀 불변).
5. 저장소 독립·민감정보 grep(트리거·오더·게시물). 사진 저작자 이름은 frontmatter `creditName`에만.

## 🔴 금지
- 커밋·푸시·pull, 빌드, 본문 수정(이미지 목적), 포털 이미지·재호스팅·차단 우회, 원 SNS 게시물 이미지 저장. 트리거에 비공개 실명·저작자 이름·옛 id·다른 서비스명·계정·홈 경로를 쓰지 않는다.

## 산출물
- 🔴 **완료 트리거 생성 필수**: `docs/triggers/uploader-35-november-posts-image-search-COMPLETE.md` — 26건 표(id · 결과 A/B/A-2/비움 · 사용 사진 출처 페이지 · 불가 사유 단계별 한 줄), 성공 수, 바뀐 파일 전체 경로, validate 결과, A-2 재사용·인접 5칸 집계. 끝나면 오더를 processed/로 옮기고 반공-슈퍼바이저에 SendMessage.
