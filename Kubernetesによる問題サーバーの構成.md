# Kubernetesについて

Kubernetesはコンテナ仮想化技術をベースとする現代のアプリケーション構築において、最も多く利用されているコンテナオーケストラレーションOSSです。

NePP CTF問題サーバーに求められる非機能要件は初期構築時現在多くはありませんが、作問者がKubernetesに触れる学習機会を増やせるようあえて高機能な拡張性を持つKubernetesを採用しています。

詳しくは [概要 | Kubernetes](https://kubernetes.io/ja/docs/concepts/overview/) を参照してください。

TODO: GKE（GCP）のWikiへのリンクを貼る

# Kubernetesクラスタ構成について

NePP CTFサーバークラスタの概要となるアーキテクチャ図は以下です

![](https://raw.githubusercontent.com/nepp-tumsat/nepp-ctf/3a7228167f39423ab859f015194f713f3554a1a2/assets/system-architecture.svg)

これから説明する各コンポーネントは `server/k8s/bases/` ディレクトリ下に宣言的に記述されています。

## Deployment (nepp-ctf-server-deployment)
[Deployment](https://kubernetes.io/ja/docs/concepts/workloads/controllers/deployment/) はKubernetesにおけるリソースの最小単位でありアプリケーションの実体となる [Pod](https://kubernetes.io/ja/docs/concepts/workloads/pods/) のデプロイについて扱います。

アプリケーションは事前にビルドされたコンテナイメージを指定し展開します。コンテナイメージの指定は `spec.template.spec.containers.image` です。

最もわかりやすいAPIは `spec.replicas` となっており、Deploymentの管理下で水平スケーリングさせるPodの個数（レプリカ数）を指定します。2025年1月現在、NePP CTFのレプリカ数は1です。

## Service (nepp-ctf-server-service)
[Service](https://kubernetes.io/ja/docs/concepts/services-networking/service/) はアプリケーションの実体であるPodをサービスとして外部もしくはクラスタ内部へ公開する役割です。NePP CTFは後者のクラスタ内部への公開です。

またレプリカが複数指定されている場合、複数Podによる負荷分散を行います。

## Gateway API (nepp-ctf-server-gateway)
前述したServiceはそのまま外部へ公開することもできますが、NePP CTFでは [Gateway API](https://kubernetes.io/ja/docs/concepts/services-networking/gateway/) を経由して外部公開をしています。一般にAPIゲートウェイと呼ばれるようなパターンです。

余談として実務の開発チームでは [Ingress](https://kubernetes.io/ja/docs/concepts/services-networking/ingress/) を利用しているケースが多いですが、Ingressは2025年1月現在非推奨となっているため Gateway APIの利用を推奨します。

Gateway APIではHTTPRoute(`server/k8s/bases/httproute.yaml`)によってHTTPリクエストのルーティングを行いますが、複数のServiceをルーティング別に指定可能です。

NePP CTFではその他のHTTPS化対応や静的IPアドレス指定をGateway APIで行なっていますが、GCP上のGKEの機能と多く連携しているため詳しくはTODOで説明します。

# Kustomize
Kubernetesマニフェスト群の管理に広く利用されているのが [Kustomize](https://kustomize.io/) でNePP CTFでも採用しています。これにより `gcloud auth login` 等のGCPセットアップが済んでいると `kubectl apply -k .` コマンド一発で全てのリソースを適用可能です。