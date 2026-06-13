# Brief: progression-and-upgrade

## Problem
敵を倒して経験値を得る仕組み(enemy-spawn-and-combat)が実装された後も、その経験値を活用してプレイヤーが成長する仕組み(レベルアップ・強化選択)が未実装。これがないとBullet Heavenとしての中核体験(倒すほど強くなる)が成立しない。

## Current State
enemy-spawn-and-combatにより敵撃破時の経験値ドロップが実装済みの前提。経験値取得、レベル管理、強化選択UI、強化の適用は未実装。

## Desired Outcome
- プレイヤーがドロップされた経験値アイテムを取得できる
- 経験値の蓄積によりレベルが上がる仕組み(モデル・しきい値)が実装されている
- レベルアップ時にゲームループが一時停止し、強化選択UI(2-3択)が表示される(DOTweenでアニメーション)
- 選択した強化がプレイヤーのステータス(player-and-cameraのモデル)に適用される
- 強化選択後、ゲームループが再開する

## Approach
project-foundationのDI/MVP規約に従い、経験値・レベルのModel/Presenter、強化選択UIのView/Presenterを実装する。経験値アイテムの取得はプレイヤーとの接触で発生し、Presenter経由で経験値/レベルモデルを更新する。レベルアップ検知時にPresenterがゲームループの一時停止と強化選択UI表示をトリガーし、選択結果をplayer-and-cameraのステータスモデルへ適用後、一時停止を解除する。

## Scope
- **In**: 経験値アイテムの取得処理、経験値/レベルモデル、レベルアップ判定、強化選択UI(表示・選択・適用)、DOTweenによるUIアニメーション、ループの一時停止/再開
- **Out**: 敵・スポーン・自動攻撃(enemy-spawn-and-combat)、タイトル・シーン遷移(title-and-loop-integration)、強化の複数種類(MVPでは2-3種類のプレースホルダー)

## Boundary Candidates
- 経験値取得処理
- 経験値/レベルモデル
- 強化選択UI(表示・選択・適用)
- ゲームループの一時停止/再開制御

## Out of Boundary
- 敵・自動攻撃・経験値ドロップの発生元(enemy-spawn-and-combat)
- タイトル画面・全体のシーン遷移(title-and-loop-integration)

## Upstream / Downstream
- **Upstream**: enemy-spawn-and-combat(経験値ドロップ)、player-and-camera(プレイヤーステータスモデル)
- **Downstream**: title-and-loop-integration(基本ループのE2E確認において、このspecの一時停止/再開制御が組み込まれる)

## Existing Spec Touchpoints
- **Extends**: enemy-spawn-and-combat, player-and-camera
- **Adjacent**: title-and-loop-integration(ループ全体の制御フローと連携)

## Constraints
- 2D、Canvas配下の表示要素として実装
- vContainerベースのMVP構成に従う
- 強化選択UIのアニメーションはDOTweenを使用
- 強化選択は「ポーズ・設定画面」ではなく基本ループの一部として扱う(スコープ外指定の対象外)
