# 빠른 배포 가이드 (GitHub Pages)

이 폴더에는 `index.html`(랜딩)과 `guestbook.html`(방명록)이 들어 있습니다.

## 1) GitHub 저장소 만들기
1. https://github.com 회원가입/로그인
2. New → 새 저장소 생성
   - 이름: 원하는 이름(예: `my-site`)
   - Public 선택

## 2) 파일 업로드
1. 저장소 화면 → **Add file → Upload files**
2. 이 폴더의 `index.html`, `guestbook.html` 업로드 → Commit

## 3) GitHub Pages 켜기
1. 저장소 상단 **Settings** → 사이드바 **Pages**
2. **Branch**를 `main`으로 선택하고 **Save**
3. 1~2분 후 상단에 배포 주소가 표시됩니다.
   - 예시: `https://아이디.github.io/my-site/`

## 4) 확인
- 랜딩: `https://아이디.github.io/my-site/`
- 방명록: `https://아이디.github.io/my-site/guestbook.html`

> **Tip**: 텍스트/색상은 각 파일 상단의 `<title>`과 CSS `:root` 토큰을 수정하세요.
