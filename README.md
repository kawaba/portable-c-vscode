# SPD Starter Kit for Visual Studio Code（C）

**C 言語の授業で使う「SPD Ready」な VS Code を、スクリプトでまとめてポータブルにセットアップする学習ツールです。**

- 無償・MIT ライセンス
- 対応言語：C
- 対応 OS：Windows（64 ビット）

IDE（VS Code）と C コンパイラ（MinGW-w64）に加えて、SPD を書くための **SPD エディタ** と、SPD からソースコードを生成するための **コード生成ルール** を一度にセットアップします。学生の PC に配れば、全員が同じ環境で「SPD を書く → AI にコードを生成させる → 実行する」まで進められます。

> Python の授業には SPD Starter Kit for Visual Studio Code（Python）、Java SE・Spring Boot の授業には SPD Starter Kit for Eclipse があります（「[関連リンク](#関連リンク)」を参照）。

---

## 特徴

### 1. ポータブルな C 開発環境を自動で構築

スクリプトを実行するだけで、10～20 分ほどで次のものがセットアップされます。インストールせずに使え、フォルダごとコピーして持ち運べます。

- MinGW-w64（GCC、GDB、Make）
- VS Code（Portable 版）と、C/C++・デバッグ支援の拡張機能
- 外部ライブラリ（raylib、stb_image、miniz、SQLite、tiny-AES-c）と、それを使うサンプルプロジェクト 8 本
- GitHub Copilot

### 2. SPD を書ける環境がそろう

- **SPD エディタ** の VS Code 拡張機能をインストールします。VS Code の中で SPD を作成・編集できます。
- SPD 表示用のフォント **PlemolJP HS** をインストールします。同梱のワークスペースは、起動したときからこのフォントでソースコードを表示します。

### 3. SPD からソースコードへの変換ルールを同梱

ワークスペースの `.github` フォルダに、SPD からソースコードを生成するためのルールとスキルが入っています。

- **GitHub Copilot**：ルールが置いてあるので、設定しなくてもすぐ使えます。
- **Claude・Gemini**：スキルのファイルを登録すれば使えます。

ルールは [SPD2Code](https://github.com/kawaba/SPD2Code) で公開しているものと同じです。

---

## SPD とは

SPD（構造化プログラム設計図）は、処理の流れを木の形で表す設計図です。SPD を書いてから AI にソースコードを生成させることで、学生はコードの書き方よりも先に「何をどの順番で処理するか」を考えるようになります。

- [SPD と SPD エディタの解説](https://k-webs.jp/spd/documents/spd-guide.html)
- [SPD エディタの基本的な操作方法](https://k-webs.jp/spd/documents/howto-spdeditor.html)
- [C 用の SPD の書き方](https://kawaba.github.io/SPD2Code/docs/html/C%E7%94%A8%E3%81%AESPD%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9.html)（入門書）

---

## クイックスタート

セットアップにはインターネット接続が必要です。

1. このリポジトリをダウンロードし（［Code］→［Download ZIP］）、展開します。
2. 展開したフォルダを、**ローカルドライブ** の適切な場所に置きます。
3. フォルダの中の **`setup.bat`** をダブルクリックします。  
   10～20 分ほど（ネットワークの速度による）で完了します。
4. **`launch-vscode.bat`** をダブルクリックして VS Code を起動します。

---

## セットアップされるもの

| 種類 | 内容 |
|---|---|
| コンパイラ | MinGW-w64（GCC 14.2.0、GDB、Make） |
| IDE | Visual Studio Code（Portable 版。最新の安定版） |
| 拡張機能 | C/C++、CMake Tools、Native Debug、clang-format、Prettier、日本語化など |
| AI | GitHub Copilot、GitHub Copilot Chat |
| SPD | SPD エディタ（VS Code 拡張機能） |
| フォント | PlemolJP HS（SPD 表示用） |
| ライブラリ | raylib 5.5、stb_image、miniz、SQLite、tiny-AES-c |

`setup.bat` は次の順に処理します。

```
1. MinGW-w64 のダウンロード・展開
2. VS Code Portable のダウンロード・展開
3. VS Code 拡張機能のインストール（SPD エディタを含む）
4. VS Code の日本語化
5. SPD 表示用のフォント PlemolJP HS のインストール
6. C言語ライブラリのダウンロード
7. クリーンアップ（セットアップ用のファイルを削除）
```

セットアップ後のフォルダ構成は次のようになります。

```
portable-c-vscode/
├── mingw64/              # MinGW-w64 コンパイラ
├── vscode/               # VS Code Portable
├── workspace/            # ワークスペース
│   ├── .github/          # SPD からコードを生成するためのルールとスキル
│   ├── .vscode/          # VS Code 設定
│   │   ├── settings.json # エディタのフォントなど
│   │   ├── tasks.json    # ビルドタスク
│   │   ├── launch.json   # デバッグ設定
│   │   └── ...
│   ├── include/          # ライブラリヘッダ
│   │   ├── raylib.h
│   │   ├── stb_image.h
│   │   ├── miniz.h
│   │   ├── sqlite3.h
│   │   └── aes.h
│   ├── lib/              # 静的ライブラリ
│   │   └── libraylib.a
│   └── projects/         # サンプルプロジェクト
│       ├── 01_http/
│       ├── 02_compress/
│       └── ...
├── launch-vscode.bat     # ★ VS Code 起動用
└── README.md
```

---

## 同梱プロジェクト

外部ライブラリを使った、次のミニアプリのサンプルが入っています（`workspace/projects`）。

| プロジェクト | ライブラリ | 内容 |
|-------------|-----------|------|
| 01_http | WinHTTP | HTTP通信（Webページ取得） |
| 02_compress | miniz | 文字列の圧縮・展開 |
| 03_png | stb_image | PNG画像のサイズ計算 |
| 04_database | SQLite | 簡単なデータベース操作 |
| 05_graphics | raylib | 図形の描画 |
| 06_crypto | tiny-AES | 暗号処理 |
| 07_math | 標準ライブラリ | 方程式の解を求める |
| 08_game | raylib | シューティングゲーム |

---

## 使い方

### VS Code の起動

必ず **launch-vscode.bat** をダブルクリックして起動してください。

このバッチファイルが以下の環境変数を設定します：
- MinGW-w64 へのパス（gcc, gdb, make）
- ライブラリへのパス（include, lib）

### ビルド方法

#### 方法1: VS Code のタスク（推奨）

1. プロジェクトフォルダ内の `main.c` を開く
2. `Ctrl+Shift+B` でビルドタスク一覧を表示
3. 対応するタスクを選択してビルド

#### 方法2: キーボードショートカット

- `F5` : デバッグ実行（ビルド→実行）
- `Ctrl+F5` : デバッグなしで実行

### デバッグ

1. ソースコードの行番号をクリックしてブレークポイントを設定
2. `F5` でデバッグ開始
3. `F10` : ステップオーバー
4. `F11` : ステップイン
5. `Shift+F5` : デバッグ終了

### GitHub Copilot の使用

#### 初回設定

1. VS Code 起動後、左下の「サインイン」をクリック
2. GitHub アカウントでログイン
3. 認証完了後、Copilot が有効になります

#### 使い方

- **コード補完**: コメントや関数名を入力すると候補が表示
- **チャット**: `Ctrl+Shift+I` で Copilot Chat を開く
- **インライン提案**: `Tab` で提案を受け入れ、`Esc` で却下

### SPD を書く

拡張子が `.spd` のファイルを作って開くと、SPD エディタで SPD を作成・編集できます。操作方法は「[SPD エディタの基本的な操作方法](https://k-webs.jp/spd/documents/howto-spdeditor.html)」を見てください。

---

## SPD からコードを生成する

### `.github` フォルダの中身

VS Code では、**ワークスペースの直下**（`workspace/.github`）に置いたルールが、ワークスペース全体で有効になります。同梱のワークスペースには最初から置いてあります。

| ファイル・フォルダ | 対象の AI | 内容 |
|---|---|---|
| `copilot-instructions.md` | GitHub Copilot | コード生成ルール（置いてあるだけで有効） |
| `Claude-skill/spd-to-c-generator.zip` | Claude | claude.ai に登録するスキル（zip のまま登録） |
| `Gemini-skill/SKILL.md` | Gemini | Gemini に登録するスキル |

### AI ごとの使い方

- **GitHub Copilot**：VS Code で Copilot にサインインし、SPD を指定して、コードの生成を頼みます。
- **Claude**：スキルを claude.ai に登録してから使います。→ [HowToClaude（C）](https://kawaba.github.io/SPD2Code/C/Claude-skill/HowToClaude.html)
- **Gemini**：スキルを Gemini に登録してから使います。→ [HowToGemini（C）](https://kawaba.github.io/SPD2Code/C/Gemini-skill/HowToGemini.html)

Claude SKILL は claude.ai（ウェブ版）で使います。無料プランでも使えますが、設定の「機能」で「ファイルの作成と編集」をオンにしてください。

### ルールの更新

同梱のルールは [SPD2Code](https://github.com/kawaba/SPD2Code) と同期しています。新しいルールが公開されたら、SPD2Code から最新のファイルを取得して `workspace/.github` を置き換えてください。

---

## 補足

### 各ライブラリの使い方

#### stb_image（画像処理）

```c
#define STB_IMAGE_IMPLEMENTATION
#include "stb_image.h"

int width, height, channels;
unsigned char* data = stbi_load("image.png", &width, &height, &channels, 0);
// ... 処理 ...
stbi_image_free(data);
```

#### miniz（圧縮・展開）

```c
#define MINIZ_IMPLEMENTATION
#include "miniz.h"

mz_ulong compressed_len = compressBound(original_len);
compress(compressed, &compressed_len, original, original_len);
uncompress(decompressed, &decompressed_len, compressed, compressed_len);
```

#### SQLite（データベース）

```c
#include "sqlite3.h"

sqlite3* db;
sqlite3_open("test.db", &db);
sqlite3_exec(db, "CREATE TABLE ...", NULL, NULL, NULL);
sqlite3_close(db);
```

#### raylib（グラフィックス）

```c
#include "raylib.h"

InitWindow(800, 600, "Title");
while (!WindowShouldClose()) {
    BeginDrawing();
    ClearBackground(RAYWHITE);
    DrawText("Hello!", 10, 10, 20, BLACK);
    EndDrawing();
}
CloseWindow();
```

#### tiny-AES（暗号）

```c
#define CBC 1
#include "aes.h"

struct AES_ctx ctx;
AES_init_ctx_iv(&ctx, key, iv);
AES_CBC_encrypt_buffer(&ctx, data, len);
```

### トラブルシューティング

#### Q: gcc が見つからない

**原因**: launch-vscode.bat を使わずに VS Code を起動した  
**解決**: 必ず launch-vscode.bat から起動してください

#### Q: raylib のウィンドウが表示されない

**原因**: ライブラリのリンク順序が間違っている  
**解決**: リンクオプションを以下の順序で指定
```
-lraylib -lopengl32 -lgdi32 -lwinmm
```

#### Q: 日本語が文字化けする

**原因**: ソースファイルのエンコーディング  
**解決**: ファイルを UTF-8 (BOM なし) で保存

#### Q: IntelliSense が機能しない

**原因**: C/C++ 拡張機能が正しく設定されていない  
**解決**: VS Code を再起動、または `Ctrl+Shift+P` → 「C/C++: IntelliSense の設定をリセット」

#### Q: SPD を Export したコメントの罫線がずれる

**原因**: PlemolJP HS フォントがインストールされていない（セットアップした PC とは別の PC にフォルダをコピーした場合など）  
**解決**: [PlemolJP のリリースページ](https://github.com/yuru7/PlemolJP/releases) から PlemolJP_HS の zip をダウンロードし、PlemolJPHS-Regular.ttf と PlemolJPHS-Bold.ttf をインストールしてください。フォントがなくても、SPD エディタの画面は正しく表示されます。

---

## 関連リンク

| リポジトリ・資料 | 内容 |
|---|---|
| [SPD2Code](https://github.com/kawaba/SPD2Code) | SPD からソースコードを生成するルールとスキル（全言語） |
| [SPD エディタ](https://github.com/kawaba/spd-editor) | SPD を作成するエディタ（HTML/JavaScript 製） |
| [SPD Editor for VS Code](https://github.com/kawaba/vscode-spd-extension) | SPD エディタの VS Code 用拡張機能（このキットでインストールされます） |
| [SPD Editor for Eclipse](https://github.com/kawaba/eclipse-spd-plugin) | SPD エディタの Eclipse 用プラグイン |
| [SPD Starter Kit for Visual Studio Code（Python）](https://github.com/kawaba/autosetup-vscode-python-book) | Python 用の姉妹版 |
| [SPD Starter Kit for Eclipse](https://github.com/kawaba/auto-setup-eclipse) | Java SE・Spring Boot 用の姉妹版 |
| [raylib 公式サイト](https://www.raylib.com/) / [stb ライブラリ](https://github.com/nothings/stb) / [SQLite 公式サイト](https://sqlite.org/) / [MinGW-w64](https://www.mingw-w64.org/) / [VS Code ドキュメント](https://code.visualstudio.com/docs) | 同梱ツール・ライブラリの公式情報 |

---

## ライセンス

このキット（スクリプト・設定ファイル）は [MIT License](LICENSE) です。

セットアップでダウンロードするライブラリ・フォントのライセンスは次のとおりです。

| ライブラリ | ライセンス | 商用利用 |
|-----------|-----------|---------|
| raylib | zlib | ○ 可能 |
| stb_image | MIT / Public Domain | ○ 可能 |
| miniz | MIT | ○ 可能 |
| SQLite | Public Domain | ○ 可能 |
| tiny-AES-c | Public Domain | ○ 可能 |
| PlemolJP HS（フォント） | SIL Open Font License 1.1 | ○ 可能 |

すべて教育目的・商用利用ともに問題ありません。
