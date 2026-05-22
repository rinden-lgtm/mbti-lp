# MBTI診断LP

ASH新入社員研修向けのMBTI診断LPです。
Google集客LPとは分離し、このフォルダ単体で独立したVercel Projectとして公開できる構成です。

## Deploy

Vercelで静的サイトとしてデプロイします。

- Vercel project name: `mbti-lp`
- Domain: `mbti.store-ash.jp`
- Root directory: このフォルダ
- Build command: なし
- Output directory: なし
- Install command: なし

`index.html` を公開ルートに配置しているため、GitHub連携後はVercelの「New Project」でこのリポジトリを選択すれば、そのまま静的サイトとして公開できます。

## Files

- `index.html`
- `style.css`
- `assets/bg-pattern.svg`
- `vercel.json`
- `.gitignore`

## GitHub

このフォルダを独立したGitHubリポジトリとしてpushしてください。

```bash
git init
git add .
git commit -m "MBTI診断LP 公開準備完了"
git branch -M main
git remote add origin <MBTI専用リポジトリURL>
git push -u origin main
```
