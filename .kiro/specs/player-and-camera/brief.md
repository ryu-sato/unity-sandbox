# Brief: player-and-camera

## Problem
project-foundationで整備された基盤の上に、Bullet Heavenの基本ループの起点となるプレイヤーの操作とカメラ追従が未実装。これがないと敵・進行システムなど後続specの実装・検証ができない。

## Current State
project-foundationによりDI/MVP規約、シーン雛形、Canvas設定が整っている前提。プレイヤーキャラクターやカメラ制御は未実装。

## Desired Outcome
- プレイヤーが入力(Input System)に応じて2D平面上を移動できる
- カメラが常にプレイヤーを中心に表示する
- プレイヤーのステータス(HP/Lv/EXPなど)を表すベースモデルが定義され、後続specから参照可能
- これらがvContainerベースのMVP構成(Model/View/Presenter)で実装されている

## Approach
project-foundationのDI/MVP規約に従い、PlayerモデルとPresenter/Viewを実装する。移動はInput Systemのアクションをvia Presenterで受け取りModelを更新、Viewに反映する。カメラはプレイヤーのTransformを参照して追従する最小実装(Cinemachineか単純な追従スクリプトかは設計フェーズで検討)。

## Scope
- **In**: プレイヤー移動、入力バインディング、カメラ追従、プレイヤーステータスのベースモデル(HP/Lv/EXPのプレースホルダー含む)、MVP実装
- **Out**: 敵・戦闘・経験値・レベルアップ・強化選択の実装(後続spec)、プレイヤーのアニメーション/見た目の本格実装

## Boundary Candidates
- プレイヤー移動・入力処理
- カメラ追従
- プレイヤーステータスモデル(他specが参照するインターフェース)

## Out of Boundary
- 敵関連の実装すべて(enemy-spawn-and-combat)
- 経験値・レベルアップ・強化選択(progression-and-upgrade)
- タイトル画面・シーン遷移(title-and-loop-integration)

## Upstream / Downstream
- **Upstream**: project-foundation(パッケージ・シーン・DI/MVP規約・Canvas設定)
- **Downstream**: enemy-spawn-and-combat(プレイヤー位置・自動攻撃の基準点として参照)、progression-and-upgrade(プレイヤーステータスモデルへ強化を適用)

## Existing Spec Touchpoints
- **Extends**: project-foundation
- **Adjacent**: enemy-spawn-and-combat(プレイヤーステータスモデルのインターフェースを共有)

## Constraints
- 2D、Canvas配下の表示要素として実装
- vContainerベースのMVP構成に従う
