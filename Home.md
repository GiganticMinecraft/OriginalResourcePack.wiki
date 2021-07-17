# OriginalResourcePack

基本的な説明は本リポジトリ内[README.md](https://github.com/GiganticMinecraft/OriginalResourcePack/blob/main/README.md)を参照してください。

## 管理者向けリリース手順
1. [UpdatedLog.md](https://github.com/GiganticMinecraft/OriginalResourcePack/blob/main/UpdatedLog.md)をすでに記載されているものと同じ書式で記載する  
→この記載が自動的にGitHub上のReleaseのリリースノートとなったり、バージョン番号の決定に使用されたりします。また、バージョン番号は基本的にマイナーバージョンアップとしてください。（リビジョン番号まで対応しています）
2. 上記変更を`main`ブランチにコミットしてプッシュする
3. GitHub Actionsから`Release resource pack`というアクションを当該ブランチで手動実行する  
→サーバーへのZIPファイル転送まで自動で行われます。ゲームサーバーが再起動された後から適用されます。