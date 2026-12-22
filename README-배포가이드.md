# 에코쟈뎅X은우 롯데몰 수지점 — 홈페이지 배포 가이드

이 폴더(`salon-site/`)는 GitHub Pages 등에 그대로 올려서 사용할 수 있는 **정적 홈페이지 패키지**입니다. 외부 CDN·외부 스크립트·외부 이미지 주소를 전혀 사용하지 않으므로, 파일만 올리면 그대로 동작합니다.

## 1. 폴더 구성

| 파일 | 용도 |
| --- | --- |
| `index.html` | 메인 홈페이지 (HTML·CSS·JS·SEO 메타·구조화 데이터 포함) |
| `404.html` | 없는 페이지 접속 시 보여지는 오류 페이지 |
| `robots.txt` | 검색 로봇 수집 허용 및 사이트맵 위치 안내 |
| `sitemap.xml` | 네이버·구글에 제출할 사이트맵 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리를 건너뛰게 하는 빈 파일 (지우지 마세요) |
| `favicon.svg` | 브라우저 탭 아이콘 |
| `images/exterior.jpg` | 매장 외관 (1280×960, 약 215KB) |
| `images/interior-1.jpg` | 매장 내부 1 (1280×721, 약 181KB) |
| `images/interior-2.jpg` | 매장 내부 2 (1280×720, 약 179KB) |
| `images/signature.jpg` | 시그니처 스타일 (1000×1000, 약 181KB) |
| `images/og-image.jpg` | 카카오톡·SNS 공유 미리보기용 1200×630 이미지 |
| `README-배포가이드.md` | 이 문서 |

## 2. 도메인 주소 치환 (배포 전 필수)

현재 모든 주소는 실제 배포 주소인 `https://douckki8006-eunwoo.github.io/` 로 반영되어 있습니다. 나중에 개인 도메인 등으로 바꿀 때는 아래를 참고하세요.

- 치환 예시: `https://douckki8006-eunwoo.github.io/` → 실제 주소
  - 사용자 사이트(`<아이디>.github.io` 저장소)라면: `https://<아이디>.github.io/`
  - 프로젝트 사이트(`<아이디>.github.io/<저장소명>/`)라면: `https://<아이디>.github.io/<저장소명>/`
  - 개인 도메인을 연결한다면: `https://www.도메인.com/`

바꿀 위치:

| 파일 | 바꿀 항목 |
| --- | --- |
| `index.html` | `link rel="canonical"`, `og:url`, `og:image`, `twitter:image`, JSON-LD의 `@id`·`url`·`image` 4개 |
| `robots.txt` | `Sitemap:` 줄 |
| `sitemap.xml` | `<loc>` 값 |
| `404.html` | 메인으로 가는 링크 `href="/"` (프로젝트 사이트라면 `href="/저장소명/"`으로) |

터미널에서 한 번에 바꾸려면 (프로젝트 사이트 예시):

```bash
cd salon-site
grep -rl "https://douckki8006-eunwoo.github.io/" . | xargs sed -i 's|https://douckki8006-eunwoo.github.io/|https://아이디.github.io/저장소명/|g'
```

치환 후 `grep -rn "douckki8006-eunwoo.github.io" .` 로 남은 곳이 없는지 확인합니다.

> 참고: `og:image`와 JSON-LD의 `image`는 `.../images/og-image.jpg`, `.../images/exterior.jpg`처럼 절대 주소여야 하므로 위 치환이 끝나면 자연스럽게 실제 주소로 바뀝니다.

## 3. GitHub 계정 만들기 → 저장소 만들기

1. <https://github.com> 에서 **Sign up** 으로 계정을 만듭니다. (아이디, 이메일, 비밀번호)
2. 로그인 후 오른쪽 위 **+ → New repository** 를 누릅니다.
3. 저장소 이름(Repository name)을 정합니다.
   - 사용자 사이트로 운영하려면: `<아이디>.github.io` (예: `douckki8006-eunwoo.github.io`)
   - 프로젝트 사이트로 운영하려면: 아무 이름 (예: `salon-site`)
4. 공개 범위는 **Public** 을 선택합니다. (GitHub Pages 무료 플랜에서 공개 저장소가 필요)
5. **Create repository** 를 누릅니다.

## 4. 파일 업로드

### 방법 A. 웹 화면에서 업로드 (가장 쉬움)

1. 만든 저장소 화면에서 **Add file → Upload files** 를 누릅니다.
2. `salon-site` 폴더 안의 **내용물 전체**(`index.html`, `404.html`, `robots.txt`, `sitemap.xml`, `.nojekyll`, `favicon.svg`, `README-배포가이드.md`, `images` 폴더)을 끌어다 놓습니다.
   - `.nojekyll` 처럼 점으로 시작하는 파일이 웹 업로드에서 빠질 수 있으니, 업로드 목록에 보이는지 꼭 확인하세요. 빠졌다면 **Add file → Create new file** 로 파일 이름을 `.nojekyll` 로 만들고 아무 내용 없이 커밋하면 됩니다.
   - 폴더째 끌어다 놓으면 `images/` 안의 파일도 함께 올라갑니다. 안 되면 `images` 폴더를 만든 뒤 그 안에 5장을 따로 올리세요.
3. 아래 **Commit changes** 에 설명(예: `첫 홈페이지 업로드`)을 쓰고 **Commit changes** 를 누릅니다.

### 방법 B. GitHub Desktop 사용

GitHub Desktop 앱으로 저장소를 Clone 한 뒤 `salon-site` 내용물을 복사해 넣고 Commit → Push 하면 됩니다.

## 5. GitHub Pages 켜기

1. 저장소의 **Settings → Pages** 로 이동합니다.
2. **Build and deployment → Source** 를 **Deploy from a branch** 로 선택합니다.
3. **Branch** 를 `main`(또는 `master`), 폴더를 `/(root)` 로 선택하고 **Save** 를 누릅니다.
4. 1~2분 뒤 위쪽에 표시되는 주소(예: `https://<아이디>.github.io/` 또는 `https://<아이디>.github.io/<저장소명>/`)를 휴대폰·PC 브라우저에서 엽니다.
5. 주소가 열리고 사진·버튼이 정상인지 확인합니다.

> 개인 도메인을 연결하려면 Settings → Pages → **Custom domain** 에 도메인을 입력하고, 도메인 업체의 DNS 설정 안내를 따라가면 됩니다. 이때 저장소 루트에 `CNAME` 파일이 자동으로 생깁니다.

## 6. 네이버 서치어드바이저 등록 (네이버 검색 노출용)

1. <https://searchadvisor.naver.com> 에 네이버 계정으로 로그인합니다.
2. **웹마스터 도구 → 사이트 등록** 에 배포한 사이트 주소를 입력합니다.
3. **소유확인** 방법을 고릅니다.
   - **HTML 파일 업로드**: 안내받은 `naverXXXX.html` 파일을 내려받아 저장소 루트에 올립니다.
   - **HTML 태그**: 안내받은 `<meta name="naver-site-verification" content="...">` 를 `index.html` 의 `<head>` 안에 붙여넣고 다시 커밋합니다.
4. 소유확인이 되면 **요청 → 사이트맵 제출** 에서 `sitemap.xml` 을 제출합니다. (`https://배포주소/sitemap.xml`)
5. **요청 → 웹페이지 수집** 에서 메인 주소를 한 번 요청해 둡니다.
6. 왼쪽 **검증 → robots.txt** 에서 정상 인식되는지 확인합니다.

## 7. 구글 Search Console 등록

1. <https://search.google.com/search-console> 에 구글 계정으로 로그인합니다.
2. **속성 추가 → URL 접두어** 에 배포 주소를 입력합니다.
3. 소유확인 방법을 고릅니다.
   - **HTML 파일**: 안내받은 `googleXXXX.html` 파일을 저장소 루트에 올립니다.
   - **HTML 태그**: 안내받은 `<meta name="google-site-verification" content="...">` 를 `index.html` 의 `<head>` 안에 붙여넣고 다시 커밋합니다.
4. 확인되면 왼쪽 **색인 → Sitemaps** 에서 `sitemap.xml` 을 제출합니다.
5. **URL 검사** 에메인 주소를 넣고 **색인 생성 요청** 을 눌러 둡니다.

> 검색 반영까지는 보통 며칠이 걸리며, 순위는 보장되지 않습니다. 네이버·구글 모두 등록 후 시간을 두고 확인이 필요합니다.

## 8. 배포 후 함께 해 두면 좋은 것

- 네이버 플레이스·카카오맵·당근 비즈프로필의 "홈페이지/웹사이트" 항목에 새 홈페이지 주소를 등록하면 검색·지도에서 정보가 일관되게 연결됩니다.
- 배포 주소가 최종 확정되면 이 문서 2번의 도메인 치환을 먼저 끝낸 뒤, 서치어드바이저·Search Console 등록 순서로 진행하세요.

## 9. 내용 수정이 필요할 때

- 모든 문구·링크는 `salon-site/index.html` 에서 바로 고칠 수 있습니다.
  - 진료·시술 안내: `<!-- ========== 시그니처 시술 ========== -->` 아래
  - 예약/영업시간: `<!-- ========== 예약 및 상담 안내 ========== -->` 아래
  - 주소·전화·채널 링크: `<!-- ========== 오시는 길 & 채널 ========== -->` 아래
  - 사업자 정보: `<footer class="site-footer">` 아래
- 가격표가 확정되면 시그니처 시술 영역이나 별도 표로 추가하고, 네이버 예약 페이지와 같은 금액인지 꼭 대조하세요. **현재는 가격을 표기하지 않았습니다.**
- 사진을 바꿀 때는 `salon-site/images/` 의 같은 파일 이름으로 교체하면 HTML을 수정하지 않아도 됩니다. (권장 규격: 가로 1280px 내외, JPEG 200KB 전후)
- 수정 후에는 같은 저장소에 다시 Commit(Push) 하면 GitHub Pages에 1~2분 안에 반영됩니다.
