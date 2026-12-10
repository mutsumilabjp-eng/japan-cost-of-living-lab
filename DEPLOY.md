# 公開のしかた

公開先は Cloudflare Pages の `jcostlab`（https://jcostlab.pages.dev/）。GitHub はコードの保管場所（GitHub Pages では公開しない）。

```bash
B=$(mktemp -d) && rsync -a --exclude='.*' --exclude='DEPLOY.md' ./ "$B/" && CLOUDFLARE_ACCOUNT_ID=b62fc180be851a8c09da4f18565587f2 npx wrangler pages deploy "$B" --project-name jcostlab --branch main --commit-dirty=true
```

値段当て（price-guess/）の利用数は Worker/D1 `jpg-stats` に記録される（コードは ~/AI_WorkSpace/japan-price-guess/stats-worker/）。
