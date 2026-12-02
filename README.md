# AIX102 바이브코딩 · 압축 실습 (나만의카페지도)

전체 강의(https://soominkim.github.io/vibe-coding/)를 실습 단계만 남겨 줄인 페이지입니다.
배포 예정 주소: https://soominkim.github.io/vibe-coding-short/

## 구성
- `index.html` — 단계별 실습 (1~6단계: 카카오 SDK → 골격 → DB 설계 → GitHub → Supabase → Storage)
- `assets/` — 원본 사이트의 style.css / copy.js와 단계별 스크린샷
- `template/` · `template.zip` — 실습 시작 폴더 (.env.local, data/cafes.json, docs/scope.md, images/). template/ 수정 후 `zip -r template.zip template -x "*.DS_Store"`로 다시 압축

## 로컬 미리보기
python3 -m http.server 8080  # → http://localhost:8080
