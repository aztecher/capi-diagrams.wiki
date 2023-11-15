# Cluster-API Deep-Dive!

このWikiページは[Cluster-API](https://github.com/kubernetes-sigs/cluster-api)についてコードベースでDeepDiveする内容のコンテンツになっています。

Cluster-APIにはすでに[優れたドキュメント](https://cluster-api.sigs.k8s.io/)が存在しており、Cluster-APIで必要になるほぼ全ての情報はこのドキュメントを参照することで解決するでしょう。  
また、これ以外にもCluster-APIでは[docs](https://github.com/kubernetes-sigs/cluster-api/tree/main/docs)配下に各種Proposalなどがまとまっているため、こちらも詳細な情報を得る上では多くの情報を提供してくれることでしょう。

このWikiページでは「コードベース」にこだわってCluster-APIを解剖していくことに焦点を置きます。
想定読者は以下のような読者です。

* Cluster-APIの詳細動作についてコードレベルで知りたい
* Cluster-APIのコードリーディングに挑戦してみたい
* Cluster-APIを利用しており、デバッグするための力をつけたい

本Wikiは既存の情報に内容な新たな情報を提供する類のものでは**ありません**。  
結果だけみると、あくまですでにある情報を違う切り口から説明する以上のものにはならないでしょう。  
しかしながら、コードベースでの洞察を得ることで特に実際に運用している管理者はCluster-APIに対してより確証をもってオペレーションを実施することができ、更に不測の事態への対応も理論建てて実施できるような基礎知識が身につくことが期待されます。

なによりWikiの執筆に当たり私自身がCluster-APIに詳しくなります ;)

もしあなたがここまでの説明を読んで興味を持ったなら一緒に力をつけていきましょう :muscle:  
コンテンツの内容に対する修正などはPRでいただけると助かります :pray:

## 免責事項

本Wikiの内容は可能な限り間違いの無いように記載するよう心がけますが、コードは日々変更されドキュメントが最新の挙動に対応していない可能性があります。  
本Wikiの内容によって生じたいかなる問題についても筆者は一切の責任を負い兼ねますのでご了承ください。

## 読者に求める前提知識について

本稿は冒頭に記載したとおり、「ビギナーズガイド」や「使い方」といった類の文章では**ありません**。  
ある程度Cluster-APIがどういうものであるかという前提知識はあるものとして議論を展開していきます。
当然すべてについて説明しないということはありませんが、一部説明が入ったり、入らなかったりというムラが出ることをご理解ください。

また、Cluster-APIはその性質上、連携するProviderによってそれぞれのIaaSのドメイン知識が必要になるケースがあります。  
例えば[cluster-api-provider-openstack](https://github.com/kubernetes-sigs/cluster-api-provider-openstack)の場合はOpenStackに関する知識、[cluster-api-provider-vsphere](https://github.com/kubernetes-sigs/cluster-api-provider-vsphere)の場合はVMware vSphereに関する知識が必要になる可能性があります。  
正確にはCluster-APIのコードのみではこれは求められませんが、実際にインフラをProvisioningするコード、いわゆるProvider側のコードの話になるとこの手の知識が要求されます。  
本稿はCluster-APIに焦点を当ててはいますが、Providerに関する部分についても議論の的になるため、暗黙にこれらの知識を仮定する可能性があります。  
もちろんすべてを知っている必要はありませんが、このような前提があることだけは認識しておいてください。　

## Contents

### [[KCP-Creation]]

KCPの作成の流れについてコードベースで確認します。
