| [< 機能実装方針](./FunctionalPolicy) | **ブランチポリシー** | [バージョン管理ポリシー >](./VersioningPolicy) |

# ブランチポリシー / Branches Policy
- Dancing☆Onigiri (CW Edition)では、複数ブランチにより管理しています。  

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/b1ed0a5a-5cb9-4699-9083-5294bdd05762" width="100%">

## master
- リリース専用ブランチ。  
コミット間違いを除き、このブランチからリリースされます。  
developブランチ以外からmasterブランチへマージすることはありません。  

## develop
- 他ブランチからのマージを受けるブランチ。  
Contributor及び管理者はこのブランチへPull Requestを行います。  
原則としてこのブランチからの直接コミットはバージョン番号を上げる場合のみです。  
- マージ間違いを防ぐため、デフォルトブランチに設定しています。  
リリース直前のブランチですが、修正が完了していないことがあります。  
このブランチのリソースを利用する場合は、  
リリース前であることを理解した上で利用をお願いします。

## support/vX
- 過去バージョンのメンテナンスブランチ。  
過去バージョンでは機能追加は行われず、  
最新版で修正した不具合の関連修正のみ行われます。  
このブランチから他のブランチへマージすることはありません。  

## feature/*
- ローカル管理用の機能追加用ブランチです。

## hotfix/*
- ローカル管理用の不具合修正用ブランチです。

<!--
```mermaid
gitGraph
   commit id:"000" tag:"v19.5.0"
   branch develop
   checkout develop
   commit id:"001"
   branch featureA
   commit id:"002-1"
   commit id:"002-2"
   checkout develop
   merge featureA
   branch featureB
   commit id:"003-1"
   commit id:"003-2"
   checkout develop
   merge featureB
   commit id:"004"
   checkout main
   merge develop tag:"v19.6.0"
   checkout main
   branch featureC
   commit id:"004-1"
   commit id:"004-2"
   checkout main
   branch support/v19
   checkout develop
   merge featureC
   checkout support/v19
   commit id:"005-1" tag:"v19.6.1"
   commit id:"005-2" tag:"v19.6.2"
   checkout develop
   commit id:"006"
   checkout main
   merge develop tag:"v20.0.0"
```
-->

| [< 機能実装方針](./FunctionalPolicy) | **ブランチポリシー** | [バージョン管理ポリシー >](./VersioningPolicy) |
