---
title: "ntw: タブだけの Wayland コンポジタを Go で作成した"
emoji: "🗂️"
type: "tech"
topics: ["wayland", "go", "linux", "wlroots", "sway"]
published: true
---

[ntw](https://github.com/Shougo/ntw)（Non Tiling Window Manager）は、ウインドウを常に1枚だけ全画面で表示し、タブとワークスペースで切り替える Wayland コンポジタです。
Go で書いていて、wlroots 0.20 を cgo で呼んでいます。ライセンスは MIT です。

- ウインドウはすべて全画面。ウインドウを並べて表示するタイリング機能はありません
- 画面の上にタブ、下のバーにワークスペースと i3bar 形式のステータス（i3status-rs など）を表示します
- 設定はシェルスクリプト（init）から `ntwctl` コマンドで行います

![](https://raw.githubusercontent.com/Shougo/ntw/main/doc/screenshot.png)
*4つの端末をタブで開き、ワークスペースを2つ使っている ntw*

# なぜ ntw を作ったか

私はこれまで i3, sway とタイル型のウインドウマネージャを使っていましたが、タイル表示が気にいっていたわけではなく、実際に使っていたのはタブ表示（tabbed レイアウト）だけでした。
みなさんもウインドウマネージャでは主にテキストエディタを表示するものと思いますが、ノート PC の小さな画面では、ウインドウを分割する意味がありません。テキストエディタの表示領域が小さくなってしまうからです。
つまりテキストエディタ以外のウインドウを同時に表示する機能が私には無駄でした。
それなら最初からタブしかないコンポジタを自作してしまったほうが実装が単純で、設定も少なく済むと考えて ntw を作りました。今は完全に i3, sway から乗り換えて普段使いしています。

私が Go を選んだのは単純にビルドが速く自分が好きな言語だったからですが、AI 開発時代には頻繁にビルドと動作確認を繰り返すので Go のビルドの高速性が向いていると感じます。

## ntw と似たウインドウマネージャについて

ntw を作った後で知りましたが、名前がよく似た [ntwm](https://github.com/Cubified/ntwm) というプロジェクトが8年ほど前からあるようです。ただし中身は別物で、ntwm は X11 用のタイル型ウインドウマネージャです（C 製、Xlib で書かれている）。

「ウインドウを1枚ずつ全画面で使う」という考え方自体は昔からあります。ただ、Wayland で使えるものは多くありません。

| 名前 | 表示 | 全画面1枚 | タブ | 主な用途 |
| --- | --- | --- | --- | --- |
| ratpoison | X11 | ○（画面の分割もできる） | なし（キーで一覧を出す） | GNU Screen のようにキーボードで操作するウインドウマネージャ |
| ntwm | X11 | なし（タイル型） | なし | 小さなタイル型ウインドウマネージャ |
| sway の tabbed レイアウト | Wayland | ○ | ○ | タイル型の一つのレイアウトとして |
| cage | Wayland | ○ | なし | 1つのアプリだけを出すキオスク用 |
| ntw | Wayland | ○ | ○ | 普段使いのデスクトップ |

X11 のウインドウマネージャは、描画と入力を X サーバーに任せられるので、Xlib だけで小さく作れます。そのため Wayland のウインドウマネージャと比較して数が多いです。
Wayland ではコンポジタが描画も入力も自分で受け持つので、実装が重くなります。ntw は wlroots にその厄介な部分を任せることで、タブの管理と設定に集中しています。

# 特徴

## タブとワークスペース

ntw では新しく開いたウインドウはタブとして加わり、全画面表示されます。タブはキーで前後に移動したり、並べ替えたり、別のワークスペースへ移動したりできます。ワークスペースは 1〜10 まで使えます。

| 操作 | ntwctl の命令 | examples/init のキー |
| --- | --- | --- |
| 次のタブ / 前のタブ | `tab next` / `tab prev` | mod+j / mod+k |
| タブを左右に動かす | `tab move left` / `tab move right` | mod+Shift+←/→ |
| ワークスペースへ移る | `workspace 3` | mod+3 |
| タブを別のワークスペースへ送る | `tab move workspace 3` | mod+Shift+3 |
| 浮動ウインドウにする | `floating toggle` | mod+Shift+space |
| 下のバーを隠す（mod を押す間だけ出る） | `bar mode toggle` | mod+m |

親ウインドウを持つダイアログは浮動ウインドウとして重ねて表示します。それ以外のウインドウも、sway の `for_window` に当たるウインドウの規則（`rule`）で浮動にできます。
たとえば examples/init は `c rule app_id=^$ title=^$ floating` で、app_id も title も持たない補助ウインドウを自動的に浮動にしています。

## 設定はシェルスクリプト

ntw は起動時に `~/.config/ntw/init` を実行します。init は普通のシェルスクリプトで、中で `ntwctl` を呼んで設定します。独自の設定ファイルの文法はありません。条件分岐やループはシェルの機能をそのまま使用します。

`ntwctl reload` で init をもう一度実行します。このとき環境変数 `NTW_RELOAD=1` が付くので、常駐プログラムを二重に起動しないように書き分けられます。

## 開いていたウインドウを元の場所に開き直す

ログインするたびに同じアプリを起動して、決まったワークスペースに並べ直すのは面倒です。v0.4.0 から、今のウインドウ配置を記録して次のログインで再現できます。

```sh
mkdir -p ~/.local/state/ntw
ntwctl session > ~/.local/state/ntw/session
```

セッション情報として書き出されるのは、1行が1ウインドウのシェルスクリプトです。ユーザーは不要な行を消したり、起動の仕方を修正したりすることが可能です。

```sh
# Mozilla Firefox
ntwctl spawn --workspace 2 --app-id firefox firefox
```

examples/init は、ログイン時にこのファイルを実行します（reload では実行しません）。さらに `ntwctl session autosave` で今の配置を自動でも保存していて、ntw が異常終了したときは、次のログインで直前の配置から始めます。

再現するのは、どのプログラムをどのワークスペースに、どのタブの順で開くかだけです。開いていたページやファイル、シェルの中身は戻りません。

`ntwctl session` は、開いているウインドウのプログラムを調べ、起動コマンドを推測して書き出します。ふつうのアプリはそのまま動きますが、次の2つは正しく分からないことがあります。

- **Flatpak や Snap のアプリ**：読み取れるのは、アプリの内側で動いているコマンドです。それで起動できないときは、`flatpak run アプリのID` のような普段の起動コマンドに書き換えます
- **X11 のアプリ**：ntw からは中継役の xwayland-satellite しか見えず、コマンドが分かりません。次のようなコメントになるので、`COMMAND` を `xterm` などに書き換え、2行目の先頭の `#` を消します

```sh
# The command is not known; fill it in.
# ntwctl spawn --workspace 3 --app-id XTerm COMMAND
```

## ntw が対応している主なプロトコル

ntw では sway で使っていた周辺のツールがそのまま動くように、よく使われるプロトコルに対応しています。

| 用途 | プロトコル | 動くツールの例 |
| --- | --- | --- |
| パネル、ランチャー、通知、壁紙 | wlr-layer-shell | waybar、wofi、mako、swaybg |
| 画面ロック | ext-session-lock | swaylock |
| 画面キャプチャ | wlr-screencopy、ext-image-copy-capture | grim、wl-mirror |
| 出力の設定 | wlr-output-management | kanshi、wdisplays、wlr-randr |
| ウインドウ一覧 | wlr-foreign-toplevel-management | rofi -show window |
| 日本語入力 | text-input-v3、input-method-v2 | fcitx5 |
| クリップボード | data-control | wl-clipboard、cliphist |

# インストールと起動

ntw ではビルド済みのパッケージは配布していないので、ソースからビルドします。ビルドには wlroots 0.20 と Go が必要です。リポジトリには、パッケージを自分で作るための Arch Linux 用の PKGBUILD（contrib/arch）と、Ubuntu 26.04 用の .deb を作るスクリプト（contrib/debian）もあります。

```sh
git clone https://github.com/Shougo/ntw
cd ntw
go build && go build ./cmd/ntwctl
sudo install -m 755 ntw ntwctl /usr/local/bin/
sudo install -m 644 contrib/ntw.desktop /usr/share/wayland-sessions/
mkdir -p ~/.config/ntw
cp examples/init ~/.config/ntw/init   # 実行権限を残したまま編集する
```

examples/init は、端末に ghostty、ステータスに i3status-rs を使います。入っていなければ、`spawn ghostty` と `bar status-command` の行を手元のものに書き換えてください。

インストールが終わったらログイン画面（ディスプレイマネージャー）で「ntw」を選べば起動します。ログイン画面を使わない場合は、テキストコンソール（tty）で `ntw` を実行するか、kmscon から `kmscon-launch-gui ntw` で起動できます。

:::message
いきなり乗り換えずに試すなら、今の Wayland セッションの中でウインドウとして動かせます。

```sh
PATH=$PWD:$PATH ./ntw -c examples/init-nested
```

この設定では mod が Alt です。Alt+Enter で端末（ghostty）を開き、Alt+Shift+E で終わります。ghostty がなければ、examples/init-nested の `spawn` の行を手元の端末に書き換えてください。
:::

ntw をログイン画面から起動した場合、ログは `journalctl -t ntw` で見られます。

:::message alert
libinput 1.33.0 と 1.33.1 では、タッチパッドの操作中に libinput の中で異常終了し、ntw ごと落ちることがありました（手元の ThinkPad 環境で確認）。libinput を 1.32.0 に戻してからは起きていません。同じ症状が出たら、libinput の版を確かめてください。
:::

# 設定の例

examples/init をもとに短くした例です。`c` は `ntwctl` を呼ぶ小さな関数で、失敗したコマンドを集めておき、最後にまとめて通知します。コマンドの打ち間違いがあっても、残りの設定はそのまま有効になります。

```sh:~/.config/ntw/init
#!/bin/sh
errs=""
c() {
	out=$(ntwctl "$@" 2>&1) || errs="$errs$*: $out
"
}

# 入力
c keyboard xkb layout us options ctrl:nocaps
c keyboard repeat 50 180
c touchpad tap on natural-scroll off
c set mod super

# バーの設定
c bar status-command i3status-rs
c bar font 'Droid Sans Mono, Noto Sans Mono CJK JP, DejaVu Sans 12'

# キーバインド
c bind mod+Return spawn foot
c bind mod+q      close
c bind mod+j      tab next
c bind mod+k      tab prev
for i in 1 2 3 4 5 6 7 8 9; do
	c bind "mod+$i"       workspace "$i"
	c bind "mod+Shift+$i" tab move workspace "$i"
done
c bind mod+Shift+c reload

# ウインドウの規則
c rule app_id=^xdg-desktop-portal-gtk$ floating

# 常駐プログラムは最初の1回だけ起動する
if [ -z "$NTW_RELOAD" ]; then
	mako &
fi

[ -n "$errs" ] && notify-send -u critical "ntw init: errors" "$errs"
```

設定を変えたら mod+Shift+c（`ntwctl reload`）で反映されます。`ntwctl` は端末から直接呼ぶこともできるので、設定を試してから init に書き足す、という進め方が可能です。

バーのフォントは、指定しなければ等幅フォント（monospace）、日本語用の等幅フォント、DejaVu Sans の順に使います。`ntwctl bar font` を引数なしで実行すると、実際に使われたフォントファイルと、入っていないフォントを表示します。

# 周辺機能

## 複数モニター対応

ntw においてタブとバーが出るのは1つの画面出力（primary）だけです。ノート PC の内蔵画面（eDP、LVDS、DSI）が点いていれば、外部モニターをつないでも内蔵画面が自動的に primary になります。ほかの出力は右に並び、全画面表示を求めたウインドウだけが出ます。たとえば `wl-mirror --fullscreen-output HDMI-A-1` で、画面をプロジェクターに映します。

- `ntwctl output HDMI-A-1 primary` で、タブを外部モニターに移せます
- wlr-output-management に対応しているので、kanshi、wdisplays、wlr-randr で画面の位置、解像度、回転を変更可能です
- ノートパソコンの蓋を閉じたら内蔵画面を止める設定もできます（`c bindswitch lid:on output eDP-1 disable`）。最後の1つの出力を止める操作は断るので、モニターがなければ何も起きません

## X11 のアプリ（XWayland）への対応

ntw は実装を複雑化しないように XWayland を内蔵していません。しかし X11 のアプリは [xwayland-satellite](https://github.com/Supreeeme/xwayland-satellite) を通して動かすことができます。
init で xwayland-satellite を起動し、`ntwctl setenv DISPLAY :0` で ntw から起動するプログラムに `DISPLAY` を渡します。xterm のキー入力、X11 と Wayland の間のクリップボード（両方向）、全画面表示を実機で確かめています。

```sh
if [ -z "$NTW_RELOAD" ] && command -v xwayland-satellite >/dev/null; then
	xwayland-satellite :0 &
	c setenv DISPLAY :0
fi
```

## リモートデスクトップ（RDP）対応

ntw は RDP に対応しています。ntw と [wrdp](https://github.com/rcarmo/wrdp)（Rust で書かれた Wayland 向けの RDP サーバー）を組み合わせると、RDP クライアントから ntw にログインできます。
つまり wrdp が従来の xrdp の役割を行うのです。ntw 自身には RDP の機能を入れていません。wrdp が ntw を headless で起動し、ntw が元から持っている Wayland のプロトコル（画面キャプチャ、仮想キーボードとマウス、クリップボード）を通して操作します。

手元の ThinkPad で、次のことを確かめています。

| 項目 | 確かめた内容 |
| --- | --- |
| クライアント | Windows のリモートデスクトップ接続（mstsc）、Linux の Remmina |
| ログイン | ローカルユーザーのパスワード（PAM）。認証の後、そのユーザーの ntw が起動する。再起動した直後、ローカルでログインしていなくても接続できる（`loginctl enable-linger` が要る） |
| 切断と再接続 | 切断してもセッションは残り、次のログインで同じ画面に戻る |
| 入力 | キーボード、マウス。Caps Lock を Ctrl にするなどの XKB の設定は wrdp.ini の `keyboard_options` で指定する |
| 画面 | クライアントのウインドウの大きさに合わせて変わる。標準ではビットマップで送る。`wrdp-openh264 enable` で H.264 にでき、VA-API のドライバーがあれば GPU で符号化する |
| その他 | クリップボード（両方向）、音声（セッションごとの PipeWire）、ファイル選択などのダイアログ（セッションごとの D-Bus） |

いつもの init が `WLR_BACKENDS=headless` で動くので、内蔵画面向けの設定はこの変数で分けられます。

```sh
if [ "$WLR_BACKENDS" != headless ]; then
	c output eDP-1 scale 1.5
fi
```

### RDP を使えるようにするまでに修正したこと

wrdp への対応はすんなりいったのですが、最初は「RDP がつながるが重い」状態でした。原因を一つずつ調べて wrdp に修正や報告を送り、下の表の問題はすべて wrdp 本体で直りました。

| 症状 | 原因 | 対処 | wrdp の issue / PR 番号 |
| --- | --- | --- | --- |
| ntw 側でコピーしたのに、クライアントには前の内容が貼られる | クライアントから受け取った内容のキャッシュを、新しくコピーした後も返していた | 選択が移ったらキャッシュを捨てる | #2 |
| PipeWire が動いていないと画面を取れず、接続できない | 自動選択が PipeWire の要るキャプチャ方式を選んでいた | PipeWire の要らない wlr-screencopy を優先する | #3 |
| RDP では Caps Lock を Ctrl にできない | 仮想キーボードが XKB の設定を受け取らない | `keyboard_options` を追加 | #5 |
| 文字を打つたびに引っかかる | 標準の balanced モードが小さな変化を保留し、次に画面全体（キーフレーム）を送り直していた | 送り直しは wrdp の作者が修正。残る小さな遅れは `mode=interactive` で避ける | #13（報告）、#15（修正） |
| Windows で表示が約0.5秒遅れる | GPU で作った H.264 の設定（SPS）が、フレームをためてから表示してよいと読める | フレームをためないと明示する | #12 |
| VA-API を有効にしてビルドできない | 依存する cros-libva が libva 2.23 に未対応 | 修正済みの版を使う | #11 |
| 画面が止まっていても CPU を1コア近く使う | 変化がなくても毎秒60回、画面全体を取っていた | 変化があったときだけ取る（約90% → 0〜5%） | #14 |

wrdp に修正が取り込まれる以前は ntw 側でパッチを当てていましたが、今は不要です。contrib/arch と contrib/debian には、これらの修正を含む版の wrdp をパッケージにするためのファイルもあります。設定の手順は README の「Remote desktop (RDP)」の節にあります。

:::message
標準のビットマップのままだと、Remmina や FreeRDP では画面が真っ黒になることがあります。`sudo wrdp-openh264 enable` で H.264 にするか、クライアント側で GFX を切ってください（FreeRDP は `-gfx`、Remmina は色数を GFX 以外にする）。

RDP で H.264 を使うときは、`/etc/wrdp/wrdp.ini` の `[performance.latency]` に `mode=interactive` を書いてください（contrib のパッケージでは最初からそうなっています）。標準の balanced は小さな変化を数フレーム保留するので、文字を打ったときの表示が少し遅れます。
:::

# ntw が向いている人、向いていない人

| 向いている人 | 向いていない人 |
| --- | --- |
| ノート PC の小さな画面で使う人 | 大きな画面で複数のウインドウを並べたい人 |
| sway や i3 でタブ表示ばかり使っている人 | タイリングの自動配置を使いこなしている人 |
| 設定をシェルスクリプトで書きたい人 | GUI の設定画面が欲しい人 |
| 外部モニターは映すだけ、という使い方の人 | 外部モニターごとに別のタブを出したい人 |
| | 仕様が安定した 1.0 を待ちたい人（ntw はまだ 0.x） |

# おわりに

ntw は、「ウインドウは全部全画面で、タブで切り替える」という一つの使い方だけを形にした Wayland コンポジタです。まだ 0.x ですが、作者は毎日これで作業しています。ntw が気になったら、まず `./ntw -c examples/init-nested` で今のセッションの中で試してみてください。不具合や要望は GitHub の issue で受け付けています。

- [Shougo/ntw](https://github.com/Shougo/ntw)（本体、README）
- [examples/init](https://github.com/Shougo/ntw/blob/main/examples/init)（設定の見本）
- [xwayland-satellite](https://github.com/Supreeeme/xwayland-satellite)（X11 アプリを動かす）
- [rcarmo/wrdp](https://github.com/rcarmo/wrdp)（RDP サーバー。ntw と組み合わせて使う）

## GitHub Sponsors について

ntw の開発は、GitHub Sponsors の支援により Claude Code を利用して行っています。
私はこれまでウインドウマネージャのことはよく分かっていませんでしたが、Claude Code を利用したからこそ驚異的な速度で開発ができました。
しかしもちろん Claude Code による開発には毎月費用がかかっていて、無料では開発の継続は困難です。
私の活動を今後も応援してもらえるのなら支援をお願いします。

https://zenn.dev/shougo/articles/github-sponsors
