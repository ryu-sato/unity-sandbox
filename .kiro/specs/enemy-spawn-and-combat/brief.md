# Brief: enemy-spawn-and-combat

## Problem
プレイヤーの移動・カメラ追従が実装された後、Bullet Heavenの核となる「大量の敵を自動攻撃で倒す」体験が未実装。これがないとEXP取得・レベルアップ・強化選択(progression-and-upgrade)の検証もできない。

## Current State
player-and-cameraによりプレイヤー移動・カメラ追従・プレイヤーステータスのベースモデルが実装済みの前提。敵キャラクター、スポーン、自動攻撃は未実装。

## Desired Outcome
- 敵がプレイヤー周辺に周期的にスポーンする
- 敵がプレイヤーに向かって移動する(追跡AI)
- プレイヤーが自動的に近くの敵を攻撃する
- 攻撃がヒットした敵は撃破され、経験値アイテムをドロップする
- 大量の敵が出現してもパフォーマンスが落ちないよう、オブジェクトプーリングなどの対策が組み込まれている

## Approach
project-foundationのDI/MVP規約に従い、敵のModel/View/Presenter、スポーナー、自動攻撃コンポーネントを実装する。スポーンと撃破時のインスタンス生成/破棄はオブジェクトプール経由で行う。自動攻撃はプレイヤーの攻撃範囲内の最も近い敵を対象とする最小ロジックとする。経験値ドロップは、progression-and-upgradeが取得処理を実装できるよう、イベントまたはドロップオブジェクトとして実装する。

## Scope
- **In**: 敵のスポーン(周期・配置)、追跡AI、プレイヤーの自動攻撃、当たり判定・撃破処理、経験値ドロップ、オブジェクトプーリング
- **Out**: 経験値の取得処理・レベルアップ・強化選択(progression-and-upgrade)、敵の複数種類・バリエーション(MVPでは1種類)

## Boundary Candidates
- 敵スポーン管理
- 敵の移動AI
- プレイヤーの自動攻撃・当たり判定
- 撃破処理・経験値ドロップ
- オブジェクトプーリング

## Out of Boundary
- 経験値取得・レベルアップ・強化選択UI(progression-and-upgrade)
- タイトル・シーン遷移(title-and-loop-integration)
- 敵・武器の複数種類

## Upstream / Downstream
- **Upstream**: player-and-camera(プレイヤー位置・ステータスモデル)
- **Downstream**: progression-and-upgrade(経験値ドロップの取得処理を実装)

## Existing Spec Touchpoints
- **Extends**: player-and-camera(プレイヤーステータスモデルを参照)
- **Adjacent**: progression-and-upgrade(経験値ドロップのインターフェースを共有)

## Constraints
- 2D、Canvas配下の表示要素として実装
- vContainerベースのMVP構成に従う
- 大量出現を想定したパフォーマンス対策(プーリング)が必要
