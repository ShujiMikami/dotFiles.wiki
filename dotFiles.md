## 含まれているファイル
### Macのbash設定ファイルたち  
.bashrc  
.bash_profile  
### Vimの設定ファイルたち  
.vimrc  
.vim/  
## 使い方
### MACの場合(shell script作成中)
これら全てを, ln -sにより,  
ユーザごとのホームディレクトリにシンボリックリンクを貼ること  
MacVimに設定を反映させるには, /Applications/MacVim.app/Resources/vim/ にある, vimrc, gvimrcを削除すること  
### Windowsの場合
setup_win.batを実行することで, Windowsのユーザーホームフォルダに, 各種ファイルのシンボリックリンクが張られる. 
