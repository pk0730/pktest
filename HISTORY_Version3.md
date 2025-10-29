# HISTORY

2025-10-29 — Placeholder history added by @pk0730.

This repository has a placeholder history entry created to ensure there is at least one commit.
No functional changes — commit created to provide history only.
``` ````

手順（ターミナル / コマンドプロンプトで実行してください）
1) Git の設定（まだ済んでなければ）
```bash
git --version
git config --global user.name "あなたの名前"
git config --global user.email "you@example.com"
```

2) HISTORY.md が置いてあるフォルダに移動する
（例: Downloads にあるとき）
```bash
cd ~/Downloads
# または Windows の場合:
# cd %USERPROFILE%\Downloads
```

3) 新しいリポジトリを初期化してブランチを作る（例として chore/add-history）
```bash
git init
git checkout -b chore/add-history
```

4) ファイルを追加してコミットする
```bash
git add HISTORY.md
git commit -m "chore: add history placeholder"
```

5) リモート（GitHub）を追加してプッシュする
- SSH（おすすめ。事前に SSH キーを GitHub に登録している場合）
```bash
git remote add origin git@github.com:pk0730/pktest.git
git push -u origin chore/add-history
```
- HTTPS（パスワードではなく Personal Access Token が必要になることがあります）
```bash
git remote add origin https://github.com/pk0730/pktest.git
git push -u origin chore/add-history
```

これで GitHub に chore/add-history ブランチが作られ、HISTORY.md がアップされます。

よくあるつまずき（短く）
- 認証エラー → SSH キーを登録するか、HTTPS の場合は GitHub の Personal Access Token（PAT）を使ってください。
- リポジトリが見つからない/権限エラー → GitHub 上のリポジトリ URL と、あなた (pk0730) のリポジトリか確認してください。
- 既にローカルにクローンがある場合は git init は不要です。クローンしたディレクトリで git checkout -b ... から始めてください。

次に私ができること（ここで代わりに実行はできませんが支援します）
- あなたがコマンドを実行したあと、出たエラーメッセージを貼ってもらえれば、原因を一緒に解決します。
- プルリクエスト（PR）を作るためのタイトルと本文をすぐに作成します。作ってほしい場合は「PR作って」だけ伝えてください。

どれを実行したいか教えてください：
- 「今すぐやる」→ 実行後に出た結果（成功メッセージやエラー）を貼ってください。
- 「手順をもっと簡単にして」→ さらに簡単な説明にします。
- 「PRの本文を作って」→ PR のタイトルと本文を用意します。