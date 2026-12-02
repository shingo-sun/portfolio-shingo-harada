# Portfolio — Shingo Harada

Single-file portfolio site (no build step). Deploy via `deploy.command`.

## Files

```
portfolio-2026-06-21/
├── index.html       # Single-file portfolio with embedded CSS + JS
├── vercel.json      # Rewrites: non-API → /index.html
├── deploy.command   # Vercel production deploy (chmod +x)
└── README.md        # This file
```

## Face photo replacement

The hero and about sections currently use SVG placeholders (warm gradient circle with low-opacity Lucide `user` icon). To replace with real photos:

1. Create `img/` directory inside this folder:
   ```
   portfolio-2026-06-21/img/harada.jpg          # 480×480 minimum, square
   portfolio-2026-06-21/img/harada-about.jpg    # 800×1000 portrait
   ```

2. In `index.html`, search for the comment `<!-- TODO: Replace with real photo at /img/harada.jpg -->` (appears twice — hero and about).

3. Replace the `<div class="avatar-placeholder">…</div>` block with:
   ```html
   <img src="/img/harada.jpg" alt="Shingo Harada" class="avatar-real">
   ```
   (Class `.avatar-real` is already defined in the embedded CSS — matches the placeholder dimensions.)

4. Redeploy: double-click `deploy.command`.

## Deploy

```bash
chmod +x deploy.command
./deploy.command
```

Sandbox/agent cannot deploy directly (Vercel proxy blocked). Run from Mac.

Canonical URL after deploy: https://harada-shingo-portfolio.vercel.app/

---

## デプロイ先について（2026-08-28 調査・重要）

> **このプロジェクトは `hsproject001` チームで稼働しており、`shingoharada-3779`（Pro）へは未移行です。**
> リポジトリ全体の規約（`me-saas/CLAUDE.md` 規則 ONBOARD §3）は「新規プロダクトは `shingoharada-3779`」を既定としていますが、
> **本プロジェクトはその例外**です。規約の文面だけを根拠に認証情報を書き換えないでください。

### 現状（実測値）

| 項目 | 値 |
|---|---|
| 稼働チーム / scope | `hsproject001` |
| orgId | `team_x1GbVgSmlxFnY0tM3OZ6ucnt` |
| projectId | `prj_2YBKtFs2ikAd4oRudlpN2ULVA16o` |
| 公開 URL | `portfolio-shingo-harada.vercel.app` / `harada-shingo-portfolio.vercel.app` |

`hsproject001` は **Pro プラン**です（CLAUDE.md に長らく「Hobby・上限到達・使用禁止」と書かれていましたが誤りで、2026-08-28 に訂正済み）。

### 確認済みの事実

- **Pro 側に本プロジェクトは存在しない。** `GET /v9/projects/prj_2YBKtFs2…?teamId=team_9e8Sx…` は `{"error":{"code":"not_found","message":"Project not found."}}` を返す
- **2つの `.vercel.app` alias はどちらも `hsproject001` 所有。** Pro のトークンからは参照できない
- したがって Pro の認証情報でデプロイすると、失敗するか Pro 側に別プロジェクトが新規作成され、alias は張り替わらない

### ⚠️ `.bak-20260811` を「正しい値」と誤認しないこと

`deploy.command.bak-20260811` と `.vercel/project.json.bak-20260811` には `shingoharada-3779` の値が入っていますが、
これは **2026-08-11 に移行を試みて適用されなかった痕跡**です。現に動いているのは `.bak` ではなく**現行ファイルの側**です。

変更前には必ず次の3点を実測してください（CLAUDE.md §3 と同じ手順）:

1. `.vercel/project.json` の `orgId` と `deploy.command` の `SCOPE` を読む
2. `GET /v9/projects/<projectId>?teamId=<orgId>` でそのチームに実在するか
3. `GET /v4/aliases/<domain>` で alias の所有チーム

### 移行するなら

Vercel 公式の **Project Transfer**（Project → Settings → General → Transfer Project）を使えば、
ドメイン・alias ごとゼロダウンタイムで移せます。`shingo.harada@synesthesias.jp` のユーザーが
**両チームの OWNER** なので実行可能です（`hs.project001@gmail.com` は移行先チームのメンバーではないため不可）。

ただし `hsproject001` には `design-system-guideline` / `scm-atlas` / `fukayomi-app` / `psi-v2` 等も同居しており、
本プロジェクト単体を移してもサブスクリプションは整理できません。移行の実益は薄く、現時点で必要性はありません。

### 🔑 認証情報の取り扱い

`deploy.command` には Vercel API トークンが**平文で直書き**されています（リポジトリ共通の運用慣行）。
`.gitignore` に `.vercel` はありますが `deploy.command` は対象外です。**このファイルを外部に共有・公開しないでください。**
`.vercelignore` の `*.bak-*` によりバックアップ類はデプロイ対象から除外されます。
