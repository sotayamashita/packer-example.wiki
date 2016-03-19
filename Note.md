> Written in Japanese :jp:

Build, test and automate server image creation.

## Hashicorp のサービス相関図

* atlas は Hasicop 唯一のオープンソースではないプロダクト、Packer、Terraform, Consul をまとめてアプリケーションをバージョンなどを指定してコラボーレーションを促すもの。
* Packer は イメージを作ってデプロイできる arifacts を作る。AMI,　Docker Container など
* Terraform は実際にインフラに状態をてきおうする
* Consul はヘルスチェックをするもの。Atls のワークフロー内で Packer のビルドステージで artifact を特定するサービス。Packer はビルドフェーズで
* Serf は


## 全体の構成



## Serverspec を使ってテスト

* [garethr/packer-serverspec-example](https://github.com/garethr/packer-serverspec-example)
* [Packer + Serverspecでテスト済み仮想マシンイメージを自動で生成する](http://qiita.com/ryuzee/items/1a7c02b3ecd4795259c0)
* [Packerで作ったAMIにServerspecを適用してちゃんとできたか確認する](https://github.com/sotayamashita/packer-example/wiki/Note/_edit)

## 参照

* [BUILD, TEST, AND AUTOMATE SERVER IMAGE CREATION](http://code.hootsuite.com/build-test-and-automate-server-image-creation/)


