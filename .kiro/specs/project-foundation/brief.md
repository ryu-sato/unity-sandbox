# Brief: project-foundation

## Problem
これからBullet Heaven系ゲームの実装を始めるにあたり、vContainerベースのMVPアーキテクチャ、DOTween、URP(2D, PC/モバイル両対応)、uLoopMCP(AI駆動Unity開発ツール)といった土台が未整備のため、各ゲームプレイ系specがそれぞれ個別にパッケージ導入・規約決定を行うと重複作業や規約のばらつきが発生する。

## Current State
現在のプロジェクトはUnity 3Dサンプルテンプレートの状態。`SampleScene.unity`のみ存在し、Title/Gameシーンは未作成。vContainer/DOTween/uLoopMCPは未導入。URPはMobile/PC両Rendererが存在するが2D・本プロジェクト用の設定はされていない。

## Desired Outcome
- uLoopMCP, vContainer, DOTweenがプロジェクトに導入され、Claude CodeがUnityエディタを駆動できる
- URPが2D・PC/モバイル両対応で設定されている
- Title/Gameの2シーンが雛形として存在し、シーン遷移の最小実装がある
- 各シーンにCanvas+CanvasScaler(FullHD基準、Scale With Screen Size)が設定されている
- vContainerによるDIコンテナ(LifetimeScope)とMVPの基本規約(フォルダ構成、Model/View/Presenterの命名・配置)が確立している

## Approach
パッケージ導入(uLoopMCP→vContainer→DOTween)→URP 2D設定→シーン雛形作成→Canvas/CanvasScaler設定→DI/MVP規約整備、の順に積み上げる。各設定は最小構成とし、後続specが拡張しやすい形にする。

## Scope
- **In**: 上記4パッケージ/設定の導入、Title/Gameシーン雛形、シーン遷移の最小実装、Canvas/CanvasScaler設定、DIコンテナ・MVP規約のドキュメント化またはサンプル実装
- **Out**: 実際のゲームプレイロジック(プレイヤー操作、敵、進行システムなど)、タイトル画面の本格的なUIデザイン

## Boundary Candidates
- パッケージ導入・開発ツールセットアップ(uLoopMCP/vContainer/DOTween)
- レンダリング設定(URP 2D, PC/Mobile Renderer)
- シーン構成(Title/Game雛形、遷移)
- UI基盤(Canvas/CanvasScaler)
- アーキテクチャ規約(DI/MVP)

## Out of Boundary
- プレイヤー、敵、進行システムなどのゲームプレイ実装(後続spec)
- サウンド、セーブ/ロード、ポーズ・設定画面

## Upstream / Downstream
- **Upstream**: なし(最初のspec)
- **Downstream**: player-and-camera, enemy-spawn-and-combat, progression-and-upgrade, title-and-loop-integration の全てがこのspecで確立する規約・設定に依存する

## Existing Spec Touchpoints
- **Extends**: なし
- **Adjacent**: なし(全specの前提となる基盤)

## Constraints
- プラットフォーム: PC/モバイル両対応
- 基準解像度: FullHD、CanvasScalerで調整
- 2D、すべての表示要素はCanvas配下
- 開発ツール: uLoopMCP (io.github.hatayama.uloopmcp) を導入し、Claude Codeとの連携(MCP接続)を設定する
