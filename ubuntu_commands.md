2026/1/22

ss -tunlp : ポート確認
git add . : 現在いるディレクトリの全てを荷造りする。"."の後にファイル名を付けることで、特定のファイルを送信することができる
git commit -m :"コマンドの解説を書くことができる"
git push origin main : このコマンドでgithubに発送することができる

2026/1/23

Bandit Level0攻略。lsでファイルを確認し、catでパスワードを取得した。
ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If

Bandit Level1攻略。特殊な名前(-など）のファイルは、パス（./)を指定しないとコマンドが誤認する場合がある。
"cat ./-" このコマンドでパスワードを確認することができた。263JGJPfgU6LtdEvgfWU1XP5yac29mFx

Bandit Level2攻略。「-(ハイフン)」で始まるファイル名をそのままcatしようとすると、プログラムが「これはファイル名ではなく、特別な設定（オプション）だ」と勘違いしてエラーになる。そこで、./(この場所にある、という意味）を先頭につけることで、「これはオプションじゃなくてファイル名だ」と明示的に教える必要がある。
"cat ./"--spaces in this filename--"　このコマンドで実行することができた。MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx

Bandit Level3攻略。lsコマンドをしてもなにも表示されなかった。ファイルがないように見えたが、Linuxでは、ファイル名の先頭が.(ドット）で始まるファイルは「隠しファイル」扱いとなって、通常のlsでは表示されない。
"ls -a"　このコマンドを実行することで隠しファイルを表示することができた。2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ

Bandit Level4攻略。ファイルのほとんどはバイナリデータで人間には読めない記号の羅列だった。ひとつずつcatをするのではなく、
"file ./*"　このコマンドを実行することで、ASCII textと表示されたファイルを見つけることができた。4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw

Bandit Level5攻略。inhereディレクトリには大量のフォルダがあった。その中から探すのは大変なので、findコマンドを使用した。
"find . -size 1033c"　このコマンドを実行することで、ちょうど1033バイトのファイルを探すというコマンド。
"cat ./file2"　このコマンドでファイル内のパスワード出力することができた。HWasnPhtq9AVKe0dmk45nxy20cvUa6EG

Bandit Level6攻略。lsコマンドを実行しても何も表示されなかった。find / -user bandit7 -group bandit6 -size 33c というコマンドを実行することで、ユーザー”bandit7"が所有していることを表し、グループ”bandit6"が所有していることを表し、サイズが33バイトであることを表す。
ほとんどは"Permission denied"と権限がないというエラーが起きた。一つだけエラーが表示されずにファイルパスが表示されたものがあった。
"cat /var/lib/dpkg/info/bandit7.password"　このコマンドを実行することでパスワードが表示された。morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj

Bandit Level7攻略。　lsコマンドで.txtのファイルが出てきたが、テキストが膨大なものが出力された。
"grep "millionth" data.txt"で"millionth"を含む行が表示されて、bandit8のパスワードが出力された。dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc

Bandit Level8攻略。 lsコマンドでdata.txtを見つけた。 
"sort data.txt | uniq -u"を実行した。
sortは行をソート。
uniq -u は重複していない行だけを表示する。
4CKMh1JI91bUIZZPXDqGanal4xvAg0JM

Bandit Level9攻略。 lsコマンドでdata.txtを見つけた。
data.txtをcatしたらバイナリコードで出力されて読めなかった。
strings data.txtで読める文字列を抽出した。
grep "=="で"=="で始まる行を探した。
FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey

Bandit Level10攻略。 lsコマンドでdata.txtを見つけた。
catしたらbase64データが出てきた。
base64 -d data.txtでbase64データをデコードした。
dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr

Bandit Level11攻略。 lsコマンドでdata.txtを見つけた。
catしたらROT13エンコードされたデータ出てきた。
ROT13はアルファベットを13文字シフトする暗号らしい。
cat data.txt | tr 'A-Za-z7 'N-ZA-Mn-za-m'した。
7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4
