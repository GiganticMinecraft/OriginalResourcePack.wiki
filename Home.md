# OriginalResourcePack

基本的な説明は本リポジトリ内[README.md](https://github.com/GiganticMinecraft/OriginalResourcePack/blob/main/README.md)を参照してください。

## 管理者向けリリース手順
1. [UpdatedLog.md](https://github.com/GiganticMinecraft/OriginalResourcePack/blob/main/UpdatedLog.md)をすでに記載されているものと同じ書式で記載する  
→この記載が自動的にGitHub上のReleaseのリリースノートとなったり、バージョン番号の決定に使用されたりします。また、バージョン番号は基本的にマイナーバージョンアップとしてください。（リビジョン番号まで対応しています）
1. [README.md](https://github.com/GiganticMinecraft/OriginalResourcePack/blob/main/README.md)の謝辞セクションを必要に応じて更新する
1. 上記変更を任意のブランチにコミットしてプッシュする
1. `main`ブランチに向けてPRを作成する
1. レビューを受けてマージしてもらう（する）
1. GitHub Actionsから`Release resource pack`というアクションを当該ブランチで手動実行する  
→Releaseにzipファイルがアップロードされます。
1. サーバー内のリソースパック等必要な更新を行ってください。具体的な手順については[こちら](https://redmine.seichi.click/projects/server/wiki/%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%83%86%E3%82%AF%E3%82%B9%E3%83%81%E3%83%A3%E6%9B%B4%E6%96%B0%E6%89%8B%E9%A0%86)を参照してください、