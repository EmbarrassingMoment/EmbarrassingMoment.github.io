---
layout: single
author_profile: true
title: "About Me (Japanese)"
permalink: /ja/
toc: true
toc_sticky: true
toc_label: "目次"
toc_icon: "list-ul"
---

**[English Page Here (英語)](/)**

はじめまして！**Kurorekishi** です。
本業では **Cocos Creator (TypeScript)** を用いた **リードプログラマ** として活動する傍ら、個人の専門領域として **Unreal Engine 5 のツール開発** や **テクニカルアート** に情熱を注いでいます。

エンジニアリングとアートの架け橋となることを得意とし、**C++, UE5, HLSL, Python** を駆使して、効率的なエディタツール開発や高品質なプロシージャル表現の制作を行っています。

**アセット管理**、**ワークフローの最適化**、そして**ツール開発**に重点を置き、アーティストが効率的に作業でき、クリエイティビティを最大限に発揮できる環境づくりを目指しています。

## 技術スキル (Technical Skills)

**ゲームエンジン (Game Engines)**
![Unreal Engine 5](https://img.shields.io/badge/Unreal_Engine_5-313131?style=for-the-badge&logo=unrealengine&logoColor=white)
![Cocos Creator](https://img.shields.io/badge/Cocos_Creator-2C3E50?style=for-the-badge&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white)

**プログラミング言語 (Languages)**
![C++](https://img.shields.io/badge/C++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5C2D91?style=for-the-badge&logo=directx&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Objective-C](https://img.shields.io/badge/Objective--C-3A95E3?style=for-the-badge&logo=apple&logoColor=white)

**ツール & DevOps**
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Backlog](https://img.shields.io/badge/Backlog-23AC38?style=for-the-badge&logoColor=white)

**専門分野 (Specialties)**
* エディタツール開発 (Editor Tool Development)
* プロシージャルマテリアル / テクニカルアート
* ワークフロー最適化 & チームリーダーシップ

## 主な職務経歴 (Work Experience Highlights)
- リードプログラマ - Cocos Creator / TypeScript (エンジニア7名、チーム25名)
- CI/CDパイプライン導入 (Jenkins, ビルド最適化)
- アーティスト・プランナー間の調整 & ワークフロー最適化
- 若手エンジニア育成 (2名、3ヶ月プログラム)

## 受託案件 (Contract Work)

### [Coloso オンライン講座](https://coloso.jp/products/technicalartist-kurorekishi-jp)
**動画講座 / UE5 プロシージャルマテリアル · Coloso (Day1 Company)**

Unreal Engine 5で、テクスチャを使わないマテリアルを作る動画講座です。
*   **扱う内容:** ブレンドモードとマテリアルドメイン、UVと極座標、時間によるアニメーション、SDFの図形とスムーズな合成、イージング付きの画面ワイプ、デカールとスキャナー演出、ナイトビジョンやVHS・CRTなどのポストプロセス。
*   **関連作品:** [ProceduralDrawingMaterialSamples](https://github.com/EmbarrassingMoment/ProceduralDrawingMaterialSamples) や [TransitionFX](https://github.com/EmbarrassingMoment/TransitionFX_Dev) で使っている技法も扱っています。
*   **講座ページ:** [Colosoで見る](https://coloso.jp/products/technicalartist-kurorekishi-jp)

### 未発表のブラウザ向けソーシャルゲーム
**Unity 6 / WebGL · クライアントエンジニア（1名体制） · 2026年8月〜**
*未発表のため、タイトルとゲームの素材は掲載していません。*

ゲームのクライアント全体を担当しています（実行時のC#が約2.6万行、エディタ拡張のツールが約2.1万行）。ディレクター、サーバーエンジニア、シナリオライターと連携して開発しています。
*   **シナリオ確認ツール:** Windows版の確認用モードで、シナリオのCSVを入れたフォルダを読み込み、本番と同じ画面で再生できます。再読み込みに対応し、セリフの文字あふれ（TextMeshProの実際の折り返しで判定）、存在しない発言者名やジャンプ先、UTF-8以外で保存されたファイルを検出します。ライターはUnityを開かずにシナリオを確認できます。
*   **エディタの自動化:** 画面やポップアップをコードで組み立てるビルダー、3200pxの立ち絵から顔アイコンを自動で切り抜く仕組み、BGM・SEの音量をEBU R128基準でそろえる処理（MP3のゲイン値だけを書き換えるので、再エンコードによる劣化がありません）。
*   **WebGLの配信:** PC向け（DXT）とスマホ向け（ASTC）の2本のビルドを出し、入口のページがブラウザの対応形式を見て振り分けます。AddressablesのCDN配信は、CORS・キャッシュ・配信失敗を再現するローカルのCDNで検証し、ビルドのデータは26MBから13MBに削減しました。
*   **サーバー連携:** Connectプロトコル（Protobuf）のクライアントと、本番と同じエラーコード・冪等性のルールで応答する内蔵のオフラインサーバーを実装し、サーバーが無くても開発・確認できるようにしました。
*   **安定性:** すべてのエラーを1つの一覧と表示で扱う仕組み、画面遷移が固まる不具合への対策、ゲームが止まったときにページ側で出すエラー表示、ブラウザのタブが裏にあってもゲームを進め続ける仕組み。
*   **テクニカルアート:** テクスチャを使わず、シェーダーだけで描くタップエフェクト。

## エンジンへの貢献 (Engine Contributions)

### Unreal Engine 5 Source Code
**[PR #14424: Fix missing Convert node in Material Editor context menu (Under Review)](https://github.com/EpicGames/UnrealEngine/pull/14424)**
*※リンクの閲覧にはEpic Gamesリポジトリへのアクセス権限が必要です。*

UE5.6/5.7で発生していたマテリアルエディタのリグレッションバグを特定し、C++による修正パッチ（Pull Request）を本家リポジトリへ提出しました。

* **課題:** 数値出力ピンからドラッグして「Break」などを検索した際、Convertノードが検索候補から除外されてしまうエンバグ。
* **根本原因の特定:** エンジンのノード検索判定(`HasCompatibleConnection`)がCDO(Class Default Object)の静的な型情報を参照しているのに対し、新仕様の`UMaterialExpressionConvert`は実行時にピンを動的生成するため、CDO上で型情報が欠落し候補から外れていることを特定。
* **解決策:** ドラッグ元のピンが数値型(`MCT_Numeric`)の場合に、対象ノードのCDOチェックを特例としてバイパスする処理をC++のエンジンコードに追加。

## プロジェクト (Projects)

### 1. [ProceduralDrawingMaterialSamples](https://github.com/EmbarrassingMoment/ProceduralDrawingMaterialSamples)
**UE5 Sample Project / テクニカルアート**

<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px;">
  <div style="flex: 1 0 45%; min-width: 250px;">
    <video src="/assets/images/procedural/radar.mp4" autoplay loop muted playsinline aria-label="Radar" style="width: 100%; border-radius: 4px;"></video>
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">レーダースイープ</p>
  </div>
  <div style="flex: 1 0 45%; min-width: 250px;">
    <video src="/assets/images/procedural/old-tv.mp4" autoplay loop muted playsinline aria-label="Old TV" style="width: 100%; border-radius: 4px;"></video>
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">レトロテレビ風エフェクト</p>
  </div>
  <div style="flex: 1 0 45%; min-width: 250px;">
    <video src="/assets/images/procedural/page-curl.mp4" autoplay loop muted playsinline aria-label="Page Curl" style="width: 100%; border-radius: 4px;"></video>
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">ページめくりトランジション</p>
  </div>
  <div style="flex: 1 0 45%; min-width: 250px;">
    <video src="/assets/images/procedural/snow.mp4" autoplay loop muted playsinline aria-label="Snow" style="width: 100%; border-radius: 4px;"></video>
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">雪の結晶</p>
  </div>
</div>

高度なシェーダー技術を実証する、テクスチャレスなプロシージャルマテリアルのサンプル集です。
*   **特徴:** レーダー、アニメーション、雪の結晶、トランジションなど多様なエフェクトを収録。
*   **コミュニティ:** GitHubで160+スター、15フォークを獲得し、高い評価を得ています。
*   **ライセンス:** MIT License。

### 2. [MIRenamer](https://github.com/EmbarrassingMoment/MIRenamer)
**UE5 Plugin / ワークフロー自動化**

<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px;">
  <div style="flex: 1; min-width: 300px;">
    <video src="/assets/images/mirenamer/workflow.mp4" autoplay loop muted playsinline aria-label="Batch Renaming Demo" style="width: 100%; border-radius: 4px;"></video>
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">バッチリネームのデモ</p>
  </div>
  <div style="flex: 1; min-width: 300px;">
    <img src="/assets/images/mirenamer/context_menu.jpg" alt="Context Menu Integration" style="width: 100%; border-radius: 4px;" loading="lazy">
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">コンテキストメニュー統合</p>
  </div>
</div>

インテリジェントなパターン認識とカスタマイズ可能なプレフィックスを備えた、Material Instanceアセットの命名を自動化するための強力なプラグインです。
*   **特徴:** バッチリネーム、作成時の自動リネーム、コマンドライン対応 (Commandlet)、多言語UI (英語/日本語)。
*   **技術的ハイライト:** コンテキストメニュー統合、アセットレジストリスキャン、複数の命名パターンからのインテリジェントなベース名抽出、CI/CDパイプラインサポート。
*   **配布:** [Fab](https://www.fab.com/listings/0523dde6-2cc5-4129-9d83-78584910d5a5) で公開中。

### 3. [TextureChannelPacker (RGBPackingTool)](https://github.com/EmbarrassingMoment/RGBPackingTool)
**UE5 Plugin / アセット最適化**

<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px;">
  <div style="flex: 1; min-width: 300px;">
    <video src="/assets/images/texturechannelpacker/workflow.mp4" autoplay loop muted playsinline aria-label="Workflow Demo" style="width: 100%; border-radius: 4px;"></video>
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">Workflow Demo</p>
  </div>
  <div style="flex: 1; min-width: 300px;">
    <img src="/assets/images/texturechannelpacker/ui_overview.jpg" alt="UI Overview" style="width: 100%; border-radius: 4px;" loading="lazy">
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">UI Overview</p>
  </div>
</div>

グレースケールテクスチャをRGBAチャンネルに統合する高性能ユーティリティで、ゲームアセットの最適化と業界標準テクスチャマップの作成に不可欠です。
*   **特徴:** 最大4枚のテクスチャを1つのRGBAアセットに統合 (スロットごとの読み取りチャンネル選択と反転に対応)、ORM・MRAなどの組み込みプリセットとカスタムプリセット、統合結果のライブプレビュー、統合済みテクスチャをチャンネルごとに分解するUnpackモード、最大16384の非正方形出力、多言語UI (英語/日本語)。
*   **技術的ハイライト:** マルチスレッドによる高速なリサイズと変換、16-bitグレースケールや32-bit浮動小数点 (SDF) を含む拡張フォーマットサポート、キャンセル可能な進捗ダイアログ、インテリジェントなデフォルト処理 (RGBは黒、Alphaは白)。
*   **動作環境:** UE5.5〜5.8、Windows / Mac / Linux。
*   **配布:** [Fab](https://www.fab.com/listings/7b231ecc-079f-45dc-9b8e-45dacc6b0771) で公開中。
*   **ライセンス:** MIT License。

### 4. [QuickBaker](https://github.com/EmbarrassingMoment/QuickBaker)
**UE5 Plugin / マテリアルベイク**

<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px;">
  <div style="flex: 1; min-width: 300px;">
    <video src="/assets/images/quickbaker/workflow.mp4" autoplay loop muted playsinline aria-label="Baking Workflow" style="width: 100%; border-radius: 4px;"></video>
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">ベイク処理のワークフロー</p>
  </div>
  <div style="flex: 1; min-width: 300px;">
    <img src="/assets/images/quickbaker/window_ja.jpg" alt="UI Overview" style="width: 100%; border-radius: 4px;" loading="lazy">
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">UI概観 (日本語対応)</p>
  </div>
</div>

動的なマテリアル表現を静的なテクスチャへ効率的に変換するためのエディタツールです。プロシージャルノイズやSigned Distance Fields (SDFs)、LUTなどをエンジン内で直接ベイクすることが可能です。
*   **特徴:** アセット(.uasset)への直接保存およびディスクへのエクスポート(PNG/EXR)、16bit浮動小数点精度のサポート、自動命名やディレクトリ管理などのワークフロー最適化機能。
*   **ライセンス:** MIT License。
*   **配布:** [Fab](https://www.fab.com/listings/b53f5488-9b96-43cd-9963-e9fedafb56e9) で公開中。
*   **関連プロジェクト:** [MaterialBaker](https://github.com/EmbarrassingMoment/MaterialBaker) — ベイクキューと複数プロパティ (Base Color / Normal / Opacity / Emissive) のベイクに対応したプラグイン。現在は開発を凍結しています。

### 5. [MarkdownAssetProject](https://github.com/EmbarrassingMoment/MarkdownAssetProject)
**UE5 Plugin / エディタツール**

<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px;">
  <div style="flex: 1; min-width: 300px;">
    <img src="/assets/images/md/editor-overview-ja.png" alt="Editor Overview" style="width: 100%; border-radius: 4px;" loading="lazy">
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">エディタの概要</p>
  </div>
  <div style="flex: 1; min-width: 300px;">
    <video src="/assets/images/md/live-preview.mp4" autoplay loop muted playsinline aria-label="Live Preview" style="width: 100%; border-radius: 4px;"></video>
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">ライブプレビュー</p>
  </div>
</div>

カスタムMarkdownアセットタイプとライブHTMLプレビューエディタを導入するUnreal Engineプラグインです。
*   **特徴:** リアルタイムプレビューを備えたデュアルペインエディタ、見出しへジャンプできるアウトラインパネル、検索と置換、Wikiリンク (`[[AssetName]]`) やコンテンツブラウザ上の任意のアセットへのリンク、プロジェクト内テクスチャのプレビューとクリップボードからの画像貼り付け、ダーク/ライトのプレビューテーマ、GitHub Flavored Markdown対応 (テーブル、タスクリスト、取り消し線)、ブループリントノードのサポート (`GetParsedHTML`, `GetRawMarkdownText`, `GetPlainText`)、英語/日本語のエディタUI。
*   **技術的ハイライト:** C言語ベースの高速なMarkdownからHTMLへの変換 (md4c)、`.md` のインポート/エクスポートと再インポート、Microsoftのmarkitdownを利用した `.pdf` / `.docx` / `.pptx` / `.html` のインポート (任意)、エディタのトランザクションと統合されたUndo/Redo、XSS対策として生HTMLをデフォルトで無効化。
*   **動作環境:** UE5.5以上、C++プロジェクト。
*   **ライセンス:** MIT License。
*   **配布:** [Fab](https://www.fab.com/listings/21ba464a-d8fa-48f5-833d-6894dbe9fe95) で公開中。

### 6. [TransitionFX](https://github.com/EmbarrassingMoment/TransitionFX_Dev)
**UE5 Plugin / 画面トランジションエフェクト**

<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px;">
  <div style="flex: 1; min-width: 300px;">
    <img src="https://raw.githubusercontent.com/EmbarrassingMoment/TransitionFX_Dev/master/docs/images/effect_iris.gif" alt="Iris Transition" style="width: 100%; border-radius: 4px;" loading="lazy">
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">アイリストランジション</p>
  </div>
  <div style="flex: 1; min-width: 300px;">
    <img src="https://raw.githubusercontent.com/EmbarrassingMoment/TransitionFX_Dev/master/docs/images/effect_spiral.gif" alt="Spiral Transition" style="width: 100%; border-radius: 4px;" loading="lazy">
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">スパイラルトランジション</p>
  </div>
</div>

テクスチャ不要のSDF数学による画面トランジションエフェクトを30種類提供する軽量UE5プラグインです。単一のBlueprintノードとデータドリブンなプリセットシステムにより、簡単に実装できます。
*   **特徴:** 30種類のビルトインエフェクト（フェード、アイリス、スパイラル、ヘキサゴン、ディゾルブ、TVスイッチオフなど）、データアセットによるプリセット管理、レイテントBlueprintノード、フェードアウト→レベル読み込み→フェードインを1ノードで行う `Open Level With Transition`、複数のトランジションを連結するシーケンス再生、レベル遷移をまたぐGameInstanceサブシステム、自動入力ブロック、オーディオ同期サポート。
*   **技術的ハイライト:** プリセット単位で切り替えられる2つの描画方式（テクスチャ不要のSDFによるポストプロセス描画と、UMG/Slate UIの上まで覆うフルスクリーンのウィジェットレイヤー描画。ウィジェットレイヤー版は15種類）、13種類のイージングカーブ、Forward/Reverse/Invertの再生モード、動的な速度制御、イベントデリゲートシステム、スクラブ再生とGIFキャプチャに対応したエディタプレビューツール。
*   **動作環境:** UE5.5+、Windows (DX12 SM6)。Blueprintのみのプロジェクトでも、C++プロジェクトでも使用可能。
*   **ライセンス:** MIT License。
*   **配布:** [Fab](https://www.fab.com/listings/82f9a51f-52e6-4a01-a637-43a4dac76c0a) で公開中。

### 7. [LoadingFX](https://github.com/EmbarrassingMoment/LoadingFX_Dev)
**UE5 Plugin / ローディング表示**

<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px;">
  <div style="flex: 1; min-width: 300px;">
    <img src="https://raw.githubusercontent.com/EmbarrassingMoment/LoadingFX_Dev/main/Docs/images/spinners.gif" alt="Bundled Spinners and Bars" style="width: 100%; border-radius: 4px;" loading="lazy">
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">同梱のスピナーとローディングバー</p>
  </div>
  <div style="flex: 1; min-width: 300px;">
    <img src="https://raw.githubusercontent.com/EmbarrassingMoment/LoadingFX_Dev/main/Docs/images/loading-icon.gif" alt="Loading Icon During Map Travel" style="width: 100%; border-radius: 4px;" loading="lazy">
    <p style="font-size: 0.8em; text-align: center; color: #888; margin-top: 5px;">マップ遷移中もローディングアイコンを表示</p>
  </div>
</div>

プロシージャルなスピナーとローディングバーのライブラリ、どこからでも表示・非表示できるプロジェクト共通のローディングアイコン、進捗付きの軽量なアセットローダーを提供するUE5プラグインです。
*   **特徴:** テクスチャ不要のSDFマテリアルによるスピナー18種とローディングバー3種、マップ遷移をまたいで維持される参照カウント方式のローディングアイコン用サブシステム (Blueprint / C++)、ちらつきを防ぐ表示遅延と最低表示時間、UMG用のスピナー/プログレスバーウィジェット、進捗表示とキャンセルに対応した非同期アセットローダー。
*   **技術的ハイライト:** ゲームスレッドがブロックされている間 (`OpenLevel` や同期ロード中) もエンジンのMoviePlayer経由で描画してアイコンを動かし続ける仕組み、ローディングアイコンとローダーを互いに依存しないランタイムモジュールに分け、必要に応じてブリッジモジュールで連携させる構成。
*   **動作環境:** UE5.5〜5.8、Windows (Linuxはコンパイル確認済み)。Blueprintのみのプロジェクトでも、C++プロジェクトでも使用可能。
*   **ライセンス:** MIT License。
*   **配布:** [Fab](https://www.fab.com/listings/8907b7ec-4db6-4bd4-9f98-2052f3f23032) で公開中。

## 技術記事 (Technical Writing)

* **【UE5】円形ワイプで学ぶ、ポストプロセスのアスペクト比補正** - Qiita
    * 円形ワイプ演出を題材に、ポストプロセスマテリアルでアスペクト比補正を行う方法を解説しました。
    * [Qiitaで読む](https://qiita.com/EmbarrassingMoment/items/11e74b18a5488e84757d)

## GitHub活動状況 (GitHub Activity)

[![Total Stars](https://img.shields.io/github/stars/EmbarrassingMoment?affiliations=OWNER&style=for-the-badge&logo=github&label=Total%20Stars&color=e3b341)](https://github.com/EmbarrassingMoment?tab=repositories)
[![Followers](https://img.shields.io/github/followers/EmbarrassingMoment?style=for-the-badge&logo=github&label=Followers&color=58a6ff)](https://github.com/EmbarrassingMoment?tab=followers)

* **UE5プラグイン:** GitHubで6本を公開し、すべて[Fab](https://www.fab.com/sellers/kurorekishi)でも配布中。
* **スター数上位:** [ProceduralDrawingMaterialSamples](https://github.com/EmbarrassingMoment/ProceduralDrawingMaterialSamples)、[TransitionFX](https://github.com/EmbarrassingMoment/TransitionFX_Dev)。

## コンタクト & リンク (Contact & Links)

*   **GitHub:** [EmbarrassingMoment](https://github.com/EmbarrassingMoment)
*   **Twitter/X:** [@endwar1338](https://x.com/endwar1338)
*   **Fab:** [My Listings](https://www.fab.com/sellers/kurorekishi)

---
[<i class="fab fa-github"></i> GitHubプロフィールを見る](https://github.com/EmbarrassingMoment){: .btn .btn--primary .btn--large}
