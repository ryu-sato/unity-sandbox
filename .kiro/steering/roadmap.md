# Roadmap

## Overview
Vampire Survivors風(Bullet Heaven)の2Dゲームを、vContainerベースのMVPアーキテクチャ・DOTween・URP(2D, PC/モバイル両対応)で構築する。最初のマイルストーンは、プレイヤー移動→敵出現→自動攻撃→敵撃破→経験値取得→レベルアップ→強化選択→ループ再開という基本ゲームループが、最小コンテンツ(敵・武器・強化各1種類)で成立する縦方向のバーティカルスライス。開発はuLoopMCP(io.github.hatayama.uloopmcp)を通じてClaude CodeがUnityエディタを駆動する形で進める。

## Approach Decision
- **Chosen**: レイヤード分解(基盤spec先行 + ゲームプレイ系specを縦に分割 + 統合specで結線)
- **Why**: パッケージ導入・アーキテクチャ規約(DI・MVP・シーン構成・Canvas設定)を基盤specに集約することで、各ゲームプレイ系specが重複作業なく独立して実装・レビュー可能になる。player→enemy→progressionの縦分割は、Bullet Heavenの基本ループにおける自然な責務境界(操作/カメラ、敵と戦闘、進行と強化)に対応する。
- **Rejected alternatives**:
  - 単一specでの一括実装: タスク数が20を超える見込みで、レビュー粒度が粗くなるため不採用
  - 「最初のプレイ可能ループ」を1specにまとめるアプローチ: アーキテクチャ基盤とゲームプレイロジックが混在し、責務境界が不明瞭になるため不採用

## Scope
- **In**: Title/Gameの2シーン構成、2D・Canvas配下のUI、FullHD基準+CanvasScaler、プレイヤー中心カメラ、自動攻撃、敵スポーン、経験値・レベルアップ・強化選択、基本ゲームループのE2E成立
- **Out**: サウンド(BGM/SE)、セーブ/ロード、ポーズ・設定画面(強化選択UIは基本ループの一部として含む)、複数ステージ/マップ、敵・武器・強化の複数種類(MVPでは各1種類)

## Constraints
- プラットフォーム: PC/モバイル両対応(URP両Renderer、CanvasScalerでスケーリング対応)
- 基準解像度: FullHD、CanvasScalerで調整
- 2D、すべての表示要素はCanvas配下
- アーキテクチャ: vContainerベースのMVP + DOTween
- 開発ツール: uLoopMCP (io.github.hatayama.uloopmcp) を通じてClaude Codeがコンパイル・テスト・シーン編集等のUnityエディタ操作を行う(ランタイムには影響しない)

## Boundary Strategy
- **Why this split**: project-foundationでパッケージ導入・シーン雛形・DI/MVP規約・Canvas設定を一括整備することで、後続specはゲームプレイロジックに集中できる。player-and-camera → enemy-spawn-and-combat → progression-and-upgrade は、Bullet Heavenの基本ループを構成するシステムを操作系→戦闘系→進行系の順に積み上げる自然な依存関係になっている。title-and-loop-integrationは最後に全システムを結線し、E2Eループの成立を確認する統合spec。
- **Shared seams to watch**:
  - player-and-cameraで定義するプレイヤーステータスモデル(HP/Lv/EXP)のインターフェースは、enemy-spawn-and-combatとprogression-and-upgradeの両方から参照されるため、早期に確定する
  - enemy-spawn-and-combatのEXPドロップとprogression-and-upgradeのEXP取得の連携部分(イベント/メッセージング方式)
  - project-foundationで定めるDI/MVPの基本規約(LifetimeScopeの分割方針、Presenter/View/Modelの命名・配置規則)は全specが従うため、最初に固める

## Specs (dependency order)
- [ ] project-foundation -- uLoopMCP/vContainer/DOTween導入、URP 2D設定(PC/Mobile)、Title/Gameシーン雛形、Canvas+CanvasScaler(FullHD基準)、DI/MVP基盤構築. Dependencies: none
- [ ] player-and-camera -- プレイヤー移動(Input System)、プレイヤー中心追従カメラ、プレイヤーステータスのベースモデル、vContainerベースMVP実装. Dependencies: project-foundation
- [ ] enemy-spawn-and-combat -- 敵の周期スポーン、追跡AI、プレイヤー自動攻撃、撃破処理、EXPドロップ、プーリング. Dependencies: player-and-camera
- [ ] progression-and-upgrade -- EXP取得、レベル/経験値モデル、レベルアップ時の強化選択UI、強化適用、ループ再開. Dependencies: enemy-spawn-and-combat
- [ ] title-and-loop-integration -- タイトルシーンUI・遷移、Gameシーンでの全システム結線、基本ループのE2E成立確認. Dependencies: project-foundation, progression-and-upgrade
