Linux Dockerジャンルにおいて作問実装のDockerfileを元にDockerイメージをGitHub Packagesへpushします

｀./github/workflows/` ディレクトリ下に `docker-publish-linux-docker-q1.yml` のような名前でワークフローを定義してください

GitHub Organizationの無料プランではPackagesのストレージに上限があるため、無闇にトリガーされないよう `git tag` でトリガーを手動化しています。

Dockerイメージ作成時は該当gitコミットに対し、　

```
git tag v0.1.0-linux-docker-q1
git push origin v0.1.0-linux-docker-q1
```

のように `semver + 問題名` のタグ付け、タグのpushをしワークフローが起動するよう手動対応をしてください
