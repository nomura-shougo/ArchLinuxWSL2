Arch Linux インストール手順(WSL2)

1. WindowsでWSL2を有効化する
管理者権限でPowerShellかコマンドプロンプトを開き、以下のコマンドを実行する
約1分で完了する
```
wsl --install
```
2. WSL有効化のためWindows PCを再起動する
3. ArchLinux をインストールする
管理者権限でPowerShellかコマンドプロンプトを開き、以下のコマンドを実行する
約30秒で完了する
```
wsl --install archlinux
```

4. Linux のパッケージを最新化する
開かれたLinuxのターミナルで以下を実行する
```
pacman -Syu
```

5. 操作用管理者ユーザーを作成する
インストール後はrootユーザーしかないため、操作用の管理者ユーザーを作成する
```
# ユーザーを作成し、管理者権限を付与できるwheelグループに追加
useradd -m -G wheel -s /bin/bash snomu

# 作成したユーザーのパスワードを設定
passwd snomu

# 念のため、rootユーザー自体のパスワードも設定しておきます
passwd
```

6. sudo をインストールする
```
# sudo と、今後必要になる開発ツール群をインストール
pacman -S sudo base-devel
```

7. エディタとしてNeovimをインストールし、システム標準のエディタとして設定する
neovimをインストール
```
pacman -S neovim
```

システム標準に設定
```
sudo sh -c 'echo "export EDITOR=nvim8" > /etc/profile.d/editor.sh'
sudo sh -c 'echo "export VISUAL=nvim" >> /etc/profile.d/editor.sh'
```

設定を読み込み
```
source /etc/profile.d/editor.sh
```

8. Windowsとクリップボード共有用の wl-clipboard をインストールする
```
sudo pacman -S wl-clipboard
```

9. Neovim でクリップボード共有用の設定を行う
Neovim 設定用フォルダを作成する
```
mkdir -p ~/.config/nvim
```

init.lua を新規作成する
```
nvim ~/.config/nvim/init.lua
```

クリップボード共有の設定を追加する
以下を追記して、wq
vim.opt.clipboard = "unnamedplus"

10. 作成したユーザーがsudoを使えるようにする
```
# visudoで設定ファイルを編集
visudo
```
開いたファイルの中で # %wheel ALL=(ALL:ALL) NOPASSWD: ALL という行を探し、先頭の # を消して保存・終了します。

11. デフォルトユーザーの変更
WSL起動時に作成したユーザーでログインするよう設定する
```
echo -e "[user]\ndefault=snomu" > /etc/wsl.conf
```

12. WSLを再起動
設定反映のため、WSLを再起動する
exit で Arch Linux から抜ける
```
exit
```

PowerShell で以下のコマンドを実行し、archlinux をシャットダウンする
```
wsl --terminate archlinux
```

次に、以下のコマンドで起動して、作成したユーザーでログインできれば成功
```
wsl -d archlinux
```

13. タスクバーにピン止め
利便性のためArch Linux をタスクバーにピン留めする
Windows の検索から archlinux を検索して、右クリックしてタスクバーにピン留めを選択する

14. 基本ツールのインストール
以下のコマンドで基本ツールをインストールする
```
sudo pacman -S git openssh wget curl
```
