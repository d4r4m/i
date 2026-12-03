# i

이미지 링크용 저장소. 업로드 페이지에서 올리면 EXIF를 지우고 `public/`에 랜덤 이름으로 저장돼요.

- 링크: `https://<배포 주소>/<이름>.png`
- 업로드 페이지: `https://<배포 주소>/up/`
- `list.json`: 올린 목록 (배포되지 않음)

## Cloudflare 설정
Cloudflare Workers로 배포돼요. `wrangler.jsonc`가 `public/` 폴더만 배포하도록 정해 둬요.
