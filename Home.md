# OriginalResourcePack

基本的な説明は本リポジトリ内[README.md](https://github.com/GiganticMinecraft/OriginalResourcePack/blob/main/README.md)を参照してください。

## 管理者向けリリース手順

1. [UpdatedLog.md](https://github.com/GiganticMinecraft/OriginalResourcePack/blob/main/UpdatedLog.md)をすでに記載されているものと同じ書式で記載する  
→この記載が自動的にGitHub上のReleaseのリリースノートとなったり、バージョン番号の決定に使用されたりする。また、バージョン番号は基本的にマイナーバージョンをあげる。
1. [README.md](https://github.com/GiganticMinecraft/OriginalResourcePack/blob/main/README.md)の謝辞セクションを必要に応じて更新する
1. 上記変更を任意のブランチにコミットしてプッシュする
1. `main`ブランチに向けてPRを作成する
1. レビューを受けてマージしてもらう（する）
1. [GitHub Actions > `Release resource pack`](https://github.com/GiganticMinecraft/OriginalResourcePack/actions/workflows/release.yml)を`main`ブランチで手動実行する  
→Releaseにzipファイルがアップロードされる。
1. サーバーへの反映（ロビーサーバーの`server.properties`の更新）は、[seichi_infra](https://github.com/GiganticMinecraft/seichi_infra)リポジトリのRenovateや[GitHub Actions](https://github.com/GiganticMinecraft/seichi_infra/blob/main/.github/workflows/verify-and-update-resource-pack-sha1.yaml)が実施するので、手順としてはこれで完了。