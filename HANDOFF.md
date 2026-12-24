# HANDOFF
## 現在
- 状態: CEO承認待ち
- 着手者: Claude Code(Mac)
- ブランチ: 37designfk/crooja-finder-banner
- 作業: トップページに適正診断(外部の診断ページ)へのバナーを追加
- 次の一手: PRの確認。承認後に main へマージし、main から npm run deploy
- 最終更新: 2026-12-24 19:50 JST

## 注意点
- 本番は Xserver。反映は `npm run deploy`(build + rsync)のみで、push や PR では反映されない
- デプロイ後は Xserver の Nginx キャッシュをクリアしないと、最大1時間ほど旧HTMLが残る
- バナー画像の作り直しは prompts/ のプロンプトを使う(public/images/finder/)

## 履歴（新しい順、書き足しのみ）
- 2026-12-24 適正診断バナー(日英、PC/スマートフォン)を追加。build とプレビューで確認、PR作成
