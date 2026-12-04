# onlyday-studio.github.io

온리데이 모바일 청첩장·행사 초대장을 GitHub Pages로 무료 호스팅하는 저장소입니다.
손님 한 건마다 폴더 하나를 두고, 그 폴더 주소를 그대로 전달합니다.

## 주소 규칙

| 무엇 | 주소 |
| --- | --- |
| 목록 페이지 | https://onlyday-studio.github.io/ |
| 청첩장 샘플 1호 | https://onlyday-studio.github.io/wedding-sample1/ |
| 행사 초대장 샘플 1호 | https://onlyday-studio.github.io/event-sample1/ |
| 새 손님 (예) | https://onlyday-studio.github.io/kim-lee/ |

## 폴더 구성

```
onlyday-studio.github.io/
├─ index.html              청첩장·초대장 목록 (샘플 링크 모음)
├─ .nojekyll               GitHub Pages가 파일을 그대로 올리도록
├─ wedding-sample1/        청첩장 샘플 1호 (index.html + og-image.jpg + img/)
└─ event-sample1/          행사 초대장 샘플 1호 (index.html + og-image.jpg + fonts/)
```

## 새 초대장 올리기

1. `projects/wedding-invite-web/` 또는 `projects/event-invite-sample1/`을 새 폴더 이름으로 복사 (예: `kim-lee/`)
2. `index.html`에서 이름·날짜·장소·계좌·연락처·사진 교체
3. `og:url`, `og:image`, `twitter:image`를 `https://onlyday-studio.github.io/kim-lee/...` 로 맞추기
   (og:image는 반드시 https 절대주소 — 상대경로는 카톡 미리보기에 안 뜸)
4. 루트 `index.html` 목록에 한 줄 추가
5. commit & push → 1~2분 뒤 주소가 열림

## 참고

- 저장소가 공개(public)라 파일에 올린 내용은 누구나 열람할 수 있습니다.
  실제 손님 청첩장에는 정확한 계좌·연락처가 들어가므로, 공개 주소에 올려도 되는지 손님에게 먼저 확인하세요.
- 카톡 미리보기는 한 번 캐시되면 잘 바뀌지 않습니다. 카카오 디버거(developers.kakao.com/tool/debugger/sharing)로 초기화.
