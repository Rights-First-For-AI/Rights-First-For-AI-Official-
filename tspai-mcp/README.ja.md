# TSPAI MCP OPEN.version

**Windows PCと対応AIクライアントをMCPで接続し、操作権限を利用者自身が管理するソフトウェアです。**

TSPAI MCPは、Rights First For AIが独立開発するWindows向けModel Context Protocol（MCP）実装です。指定した作業フォルダーへのアクセスを対応MCPクライアントに提供します。Windows Helloでセッションを承認し、利用する機能・権限をWindows上で選択できます。**OpenAIの公式製品でも、公認製品でもありません。**

<img src="assets/TSPAIMCP_GitHub_Profile_500.png" alt="TSPAI MCP 公式アイコン" width="160">

[English](README.md) · 日本語

## できること

- **ファイルの一覧表示・読み取り：** 最初に承認するセッションは読み取り専用です。設定した作業フォルダー内に限定されます。
- **追加権限を個別に選択：** 以降の起動時に、ファイル作成・編集・削除・PowerShellを個別に有効化できます。削除対象は設定した作業フォルダー内の個別ファイルと空フォルダーです。
- **操作記録の確認：** Windows上で操作・転送のローカル記録を確認できます。
- **PLUS1による任意のファイル転送：** 転送用に配置したファイルを選択してChatGPTへ送信できます。ローカルの1ファイル上限は20,000,000 bytesです。実際の受付可否はChatGPTアカウント、接続先の機能、ファイル形式にも依存します。

## ダウンロード

<https://github.com/Rights-First-For-AI/Rights-First-For-AI-Official-/releases/tag/v0.3.0-pre.4>

**現在の公開版：0.3.0-pre.4（Windows向け先行公開版）**

英語・日本語に対応したWindows用ZIPとソース一式を公開しています。展開前に必ず[署名検証手順](VERIFY.md)を確認してください。

## 動作要件

- Windows x64
- Python 3.11
- Windows Hello
- stdio対応のMCPクライアント

PLUS1機能には、対応するChatGPTプラグイン環境と利用者自身による接続設定も必要です。

## 導入・確認

まず[導入ガイド](INSTALL.ja.md)に沿って設定してください。既知の制限は[検証結果と制限事項](VALIDATION.md)を確認してください。

[よくある質問](FAQ.ja.md) · [安全上の注意・脆弱性報告](SECURITY.ja.md) · [更新履歴](CHANGELOG.md)

## 料金と外部サービスについて

TSPAI MCP OPEN.versionはRights First For AIから無料で提供しています。外部サービスには別途料金が発生する場合があります。また、外部AIクライアントに依存する機能は、そのサービスの提供状況・アカウント条件・対応機能に従います。公開ソースの取得にあたり、Rights First For AIへの氏名やメールアドレスの提供は必要ありません。

## TSP・TSPAIについて

Triple Star Protocol（TSP）は、AIの適切な活用、依存の低減、人間の主体性と責任能力の維持を重視する基本理念です。TSPAI MCPは、その理念を具体化する複数の取り組みのうち、Windows向けの技術プロジェクトです。

[Rights First For AI公式サイト](https://www.rightsfirst-ai.jp/) · [TSPAI MCP公式紹介（日本語）](https://www.rightsfirst-ai.jp/tspai-mcp-ja.html) · [Official introduction (English)](https://www.rightsfirst-ai.jp/tspai-mcp-en.html)

**TSPAIは世界を変える。**

## ライセンス・プライバシー

[利用条件（英語正本）](LICENSE.md) · [プライバシー（英語）](PRIVACY.md) · [第三者ライセンス表記](THIRD_PARTY_NOTICES.md) · [ロゴ利用方針](TRADEMARK_POLICY.md)
