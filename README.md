# NIGHTREIGN AIコンパニオン v1.4.0

『ELDEN RING NIGHTREIGN』のプレイ画面を見ながら、戦況に合わせて日本語で声をかける非公式のWindows向けツールです。画面を外部キャプチャして認識します。ゲームへの注入やメモリ読み取りは行いません。

## できること

- 出撃、戦闘、味方のダウン・復帰、確認できた勝敗などに反応します。設定によっては探索中の雑談や戦闘の振り返りも行います。
- 対応ボスの弱点・攻略ヒント、襲撃、夜の王の候補、第2収縮の予告を設定できます。第2収縮タイマーは予測値、夜の王の候補は推定です。
- 声だけでも、字幕と立ち絵を表示しながらでも使えます。声、話し方、表情、表示位置は個別に調整できます。

本アプリは個人制作・非商用で、無償配布しています。

## ダウンロード

[v1.4.0 のリリースノート](https://github.com/mement-O/nightreign-companion-release/releases/tag/v1.4.0)を確認のうえ、ご利用に合うZIPを選んでください。

- [固定版（Windowsのユーザー領域に設定を保存）](https://github.com/mement-O/nightreign-companion-release/releases/download/v1.4.0/NightreignCompanion-1.4.0-windows-x64.zip)
- [移動可能版（展開先に設定を保存）](https://github.com/mement-O/nightreign-companion-release/releases/download/v1.4.0/NightreignCompanion-1.4.0-windows-x64-movable.zip)
- [今回の配布ファイルのSHA-256一覧](https://github.com/mement-O/nightreign-companion-release/releases/download/v1.4.0/SHA256SUMS.txt)

## はじめ方

1. Windows 10/11 x64とゲーム本体をご用意ください。Pythonは不要です。正式配布元でZIPのファイル名とSHA-256を確認し、書き込み可能なローカルフォルダーに**すべて展開**します。
2. 展開先の一番上の `NightreignCompanion.exe` を開きます。初回はMicrosoftランタイム利用条件をご確認ください。既存フォルダーに上書き展開しないでください。
3. 初期設定は**ローカル定型文＋Windows標準日本語音声**で、APIキーは不要です。ゲームを起動し、ホームの「監視状況・操作」→「監視開始」を押します。ひと通り遊んだら「停止」し、「ログ」→「出撃まとめ」を確認できます。

### 初回起動時のWindows警告について

起動用の `NightreignCompanion.exe` にはWindowsのコード署名（Authenticode）がないため、初回起動時にMicrosoft Defender SmartScreenの「Windows によって PC が保護されました」という警告が表示されることがあります。更新用パッケージには専用の署名がありますが、Windowsのコード署名とは別です。

<img src="images/smartscreen-warning.png" width="300" alt="Microsoft Defender SmartScreenの「Windows によって PC が保護されました」という警告の例">

1. ZIPが[本アプリの正式配布ページ](https://github.com/mement-O/nightreign-companion-release/releases/tag/v1.4.0)から取得したものか確認します。
2. 展開前のZIPのSHA-256を計算し、[SHA-256一覧](https://github.com/mement-O/nightreign-companion-release/releases/download/v1.4.0/SHA256SUMS.txt)で**同じファイル名**の値と照合します。[計算方法](https://mement-o.github.io/nightreign-companion-release/#windows-smartscreen)は利用マニュアルにあります。
3. 配布元とハッシュの両方を確認でき、そのファイルを信頼できる場合に限り、この警告画面の「詳細情報」から「実行」を選びます。

配布元が不明、ハッシュが不一致、確認できない場合は実行しないでください。「実行」が表示されない場合や、別の脅威の警告が出た場合も中止し、Windowsの保護設定は変更しないでください。

[画面付き利用マニュアル](https://mement-o.github.io/nightreign-companion-release/) · [バックアップと移行](https://mement-o.github.io/nightreign-companion-release/#maintenance) · [変更履歴](CHANGELOG.md) · [クレジット](docs/CREDITS_JA.md)

## 設定・更新・注意

- **固定版**はWindowsユーザー領域に設定を保存します。**移動可能版**は展開先の `user-data` に設定を保存し、正常終了後にフォルダー全体を移動できます。APIキーは別管理で、別PCまたは別Windowsユーザーでは再登録が必要です。
- VOICEVOXは任意・別途導入です。音声と文章生成は別設定です。OpenAI・Geminiを利用する場合は提供元のAPIキーが必要で、別途利用料や利用条件が適用されます。通常のChatGPT等の月額契約とは別です。
- 更新はアプリの「アップデートを確認」から。適用前に設定をバックアップし、表示された版と更新説明を確認してください。既存版のフォルダーに新規導入用ZIPを重ねないでください。
- HUDの遮蔽、解像度、特殊な戦闘などによって見逃しや遅れが起きます。2日目への移行が遅れ、第2夜の反応がない場合があります。ゲーム内の実表示を優先してください。
- 本ツールはゲーム開発元・販売元、VOICEVOX開発元による公認、提携、サポートを受けていません。ゲーム・キャラクター・第三者素材の権利は各権利者に帰属します。

