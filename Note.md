> Written in Japanese :jp:

Build, test and automate server image creation.

## HashiCorp のツール相関図

```
Application Code  
     ⇩  
  ┏ 　　Build w/ Packer    
  ┃ 　　　　⇩  
Atlas 　Artifact  
  ┃ 　　　　⇩  
  ┗ 　　Deployment w/ Terraform   
     ⇩  
Application w/ Consul
```

Hashicorp ではいくつもの便利なツールを提供しているので Packer を使うついでにそれぞれの相関関係を調べてみました。おそらく Packer のみで使うよりもその他のツールと共に使うことでより優れた環境を作れると思います。

**[Atlas](https://atlas.hashicorp.com/session)** は Packer や Terraform、Consul をまとめてアプリケーションをバージョン、監視しやすい、再利用しやすいプロセスを提供する。

**[Packer](https://www.packer.io/)** は AMI や Docker Container のようなイメージを作ることができるツール。

* atlas は Hasicop 唯一のオープンソースではないプロダクト、Packer、Terraform, Consul をまとめてアプリケーションをバージョンなどを指定してコラボーレーションを促すもの。
* Packer は イメージを作ってデプロイできる arifacts を作る。AMI,　Docker Container など
* Terraform は実際にインフラに状態をてきおうする
* Consul はヘルスチェックをするもの。Atls のワークフロー内で Packer のビルドステージで artifact を特定するサービス。Packer はビルドフェーズで
* Serf は


## Packer 構成

```diff
Application Code  
+     ⇩       　　       ┏━ Builders
+  ┏ 　　Build w/ Packer ╋━ Provisioners
+  ┃ 　　　　⇩   　　　　 ┗━ Post-processors
 Atlas 　Artifact  
   ┃ 　　　　⇩  
   ┗ 　　Deployment w/ Terraform   
     ⇩  
Application w/ Consul
```

## Serverspec を使ってテスト

* [garethr/packer-serverspec-example](https://github.com/garethr/packer-serverspec-example)
* [Packer + Serverspecでテスト済み仮想マシンイメージを自動で生成する](http://qiita.com/ryuzee/items/1a7c02b3ecd4795259c0)
* [Packerで作ったAMIにServerspecを適用してちゃんとできたか確認する](https://github.com/sotayamashita/packer-example/wiki/Note/_edit)

## 参照

* [BUILD, TEST, AND AUTOMATE SERVER IMAGE CREATION](http://code.hootsuite.com/build-test-and-automate-server-image-creation/)


