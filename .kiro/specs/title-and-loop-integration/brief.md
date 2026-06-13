# Brief: title-and-loop-integration

## Problem
個別specで実装されたプレイヤー操作・敵戦闘・進行システムが、タイトル画面からの導線とシーン遷移を含めてエンドツーエンドで結線・成立しているかが未確認。基本ゲームループ(移動→出現→自動攻撃→撃破→経験値→レベルアップ→強化選択→再開)が連続して動作することを保証する仕組みが必要。

## Current State
project-foundationによりTitle/Gameシーンの雛形は存在するが、タイトルUIや本格的なシーン遷移は未実装。player-and-camera, enemy-spawn-and-combat, progression-and-upgradeはGameシーン内の各システムを実装済みだが、シーン全体としての結線は未確認。

## Desired Outcome
- Titleシーンに開始UI(スタートボタン等)があり、Gameシーンへ遷移できる
- Gameシーンで、player-and-camera/enemy-spawn-and-combat/progression-and-upgradeの各システムが正しく結線され、初期化される
- 基本ゲームループ(プレイヤー移動、敵出現、自動攻撃、敵撃破、経験値取得、レベルアップ、強化選択、再開)が中断なく繰り返し成立する

## Approach
project-foundationのシーン雛形・DI規約に基づき、Titleシーンに最小限のUI(Canvas配下)とシーン遷移処理を実装する。Gameシーンでは各specで実装されたLifetimeScope/Presenterを正しい順序で初期化・結線するルートコンポジションを実装し、基本ループが連続して動作することをPlayモードで確認する。

## Scope
- **In**: Titleシーンの開始UI、Title→Gameのシーン遷移、Gameシーンのルートコンポジション(各システムの結線・初期化順序)、基本ループのE2E動作確認
- **Out**: タイトル画面の本格的なビジュアルデザイン、ゲームオーバー/リスタート(本MVPの基本ループには再開のみが含まれ、ゲームオーバーは対象外)、セーブ/ロード、複数ステージ

## Boundary Candidates
- タイトルシーンUI・遷移
- Gameシーンのルートコンポジション(DI結線)
- 基本ループのE2E確認

## Out of Boundary
- 各システムの内部実装(player-and-camera, enemy-spawn-and-combat, progression-and-upgradeが担当)
- サウンド、セーブ/ロード、ポーズ・設定画面、複数ステージ

## Upstream / Downstream
- **Upstream**: project-foundation(シーン雛形・DI規約)、player-and-camera, enemy-spawn-and-combat, progression-and-upgrade(各システム実装)
- **Downstream**: なし(現時点での最終spec。基本ループ成立後の追加コンテンツは将来のroadmap拡張で検討)

## Existing Spec Touchpoints
- **Extends**: project-foundation, player-and-camera, enemy-spawn-and-combat, progression-and-upgrade
- **Adjacent**: なし

## Constraints
- 2D、すべての表示要素はCanvas配下
- 基準解像度FullHD、CanvasScalerで調整
- vContainerベースのMVP構成・DI規約に従う
