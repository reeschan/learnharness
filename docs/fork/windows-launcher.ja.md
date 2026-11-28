# Windows の起動ショートカット

[English](windows-launcher.md)

`main` の最新を、インストーラーを作らずに使うためのショートカットです。起動のたびに `origin/main` に追従し、コミットが変わったときだけビルドし直します。

- **LearnHarness Fork**: [Pake](https://github.com/tw93/Pake) で作った軽い窓 (WebView2) で開きます。窓を閉じるとサーバーも止まります。
- **LearnHarness Fork (Web)**: 既定のブラウザーで開きます。サーバーは最小化したコンソールで動き、その窓を閉じると止まります。

どちらも同じサーバーを使います。この PC からは `http://127.0.0.1:3010` で開き、同じ Wi-Fi のスマホからも開けます ([同じ Wi-Fi のスマホから開く](#同じ-wi-fi-のスマホから開く))。片方がサーバーを動かしている間は、もう片方は更新せずにそのサーバーを開きます。サーバーを止めるのは、それを起動した側だけです。

## 前提

- Node.js と git
- Pake の窓を作るための Rust 1.85 以上と、Visual Studio Build Tools (「C++ によるデスクトップ開発」)。WebView2 は Windows 11 に入っています

## セットアップ

```powershell
powershell -ExecutionPolicy Bypass -File scripts\windows\setup.ps1
```

`setup.ps1` は次のことをします。

1. `%USERPROFILE%\apps\learnharness` に `origin/main` を clone します (`-AppDir` で場所を変えられます)。
2. `pake-cli` が無ければ `npm install -g` で入れ、`%LOCALAPPDATA%\LearnHarness Fork Launcher\LearnHarnessFork.exe` を作ります。初回の Rust のビルドには数分かかります。
3. Windows のファイアウォールに、受信の規則 `LearnHarness Fork (TCP 3010)` を足します。このポートを、プライベートのネットワークでだけ許します。管理者の確認が 1 回出ます。規則が既にあれば何もしません。断っても残りの準備は続きますが、もう一度実行して規則を足すまでスマホからはつなげません。
4. デスクトップとスタートメニューに 2 つのショートカットを作ります。ショートカットは clone の中の `scripts\windows` を実行するので、pull すると起動スクリプトも新しくなります。

最初の起動では `npm ci` と `next build` が走るため、数分かかります。

## 起動のたびの更新

1. `git fetch origin main` のあと、`git merge --ff-only` で進めます。オフラインのとき、clone が `main` 以外のブランチのとき、追跡しているファイルに変更があるときは、更新を飛ばして今のビルドで起動します。
2. `package-lock.json` (プラグインのものを含む) が変わったときだけ、`npm ci` と `npm run plugins:setup` を実行します。
3. HEAD が前回のビルドと違うときだけ、`npm run build` と `node scripts/build-server.mjs` を実行します。ビルドの標準入力は空にするので、`next build` が出す「Next.js を更新するか」のメニューは出ません (メニューで更新すると clone の `package.json` が変わり、追従が止まるためです)。ビルドが書き換える `next-env.d.ts` は、次の更新の前に元に戻します。
4. `.next/standalone/server.js` を `0.0.0.0:3010` (すべてのネットワーク) で起動し、スマホで開く URL をコンソールに出します。

## 同じ Wi-Fi のスマホから開く

サーバーを起動したとき、または動いているサーバーを使い回すとき、コンソールに `From a phone on the same Wi-Fi: http://192.168.1.23:3010` のような行が出ます。その URL をスマホで開きます。この行は **(Web)** のコンソールで見えます。アプリ版はコンソールを隠すので、(Web) を使うか、`ipconfig` を実行して Wi-Fi のアダプターの「IPv4 アドレス」を見てください。アドレスは、ルーターが割り当て直すと変わることがあります。

- Windows で、その Wi-Fi を **プライベート ネットワーク** にしておく必要があります (設定 → ネットワークとインターネット → Wi-Fi → そのネットワーク → ネットワーク プロファイルの種類)。パブリックのネットワークでは規則が効かないので、スマホからはつなげません。
- **Web 版にはログインがありません。** 同じネットワークにいる人は誰でも、すべてのチャットと設定を読めて、保存したキーを書き換えられ、この PC でエージェントを動かせます。信頼できるネットワークでだけ使い、要らないときはランチャーを閉じてください。

## データ

学習データと API キーは、配布版のアプリと同じ `%APPDATA%\LearnHarness Fork\data` と `%APPDATA%\LearnHarness Fork\auth.json` に置きます。clone を作り直しても消えません。後でインストーラー版を入れても同じデータを使います。同時に動かすと 2 つのサーバーが同じデータを読み書きするので、どちらか一方だけを動かしてください。

## 制限

- Pake の窓とブラウザーは Web 版として動きます。デスクトップアプリだけの機能 (添付したファイルをパスのまま渡す機能や、サブスクリプションのログインなど) は使えません。
- ポートを変えるときは、`setup.ps1 -Port <番号> -RebuildPake` を実行して、窓とショートカットを作り直します。3000〜3005 は開発用なので避けてください。
