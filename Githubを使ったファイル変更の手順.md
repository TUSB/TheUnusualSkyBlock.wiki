# Githubを使ったファイル変更の手順

Githubを使ってファイル変更をする際の手順をまとめる

## 目次

# 1. Issueを立てる
https://github.com/TUSB/TheUnusualSkyBlock/issues にアクセスする。

右上にある「New Issue」をクリックする。
![image](https://github.com/user-attachments/assets/f7e7824a-ced2-4e21-8461-6e07824aea87)

このような画面が表示されるので、上から3つのうち目的に合ったものを選択する。今回は「開発用のタスク」で進める。
![image](https://github.com/user-attachments/assets/ba018010-f805-4321-ba5d-7d68e00d7302)

入力フォームに沿って入力する。入力が完了したら、左下の「Create Issue」をクリックするとIssueが作成される。

![image](https://github.com/user-attachments/assets/92e704c3-eb01-4322-b9e8-118ac6c18bfd)

## Issueの右上にある設定
これらの設定は、歯車マークを押すことで変更できる。

Assigneesは担当者を設定する場所。

Labelsはラベルを設定する場所。開発バージョンのタグ、優先度に合ったタグをつける。自身が開発しない/できない場合には「担当募集」タグをつける。

Typeは種類を示す場所。Bugはバグ報告に、Featureはアイデア、機能開発の場合につける。

ProjectはIssueの進捗状況をまとめる機能。bug、feature、ideaのうち対応したものを付け、Statusのランを「開発進行中」にする。
![image](https://github.com/user-attachments/assets/ef7f155a-4bef-467a-bcbb-72832860ea3d)


# 2. ブランチの作成
※ここではGithubブラウザでの作業手順を示すが、VSCodeから作成することもできる。

作成したIssueの右下にある「Create a branch」をクリックする。

![image](https://github.com/user-attachments/assets/2a4f9fa2-645b-4b25-8b41-91b3233f2a24)

「Branch name」の下にブランチ名を入力する。
ブランチ名は機能開発なら `feature/[簡単な説明]` 、修正なら `fix/[簡単な説明]` でなければならない。
また、[簡単な説明]は英語で書かないと不具合が起こる可能性がある。

「Branch source」は基本的にそのままでよい。
1.19.4の修正と1.21.1の開発を同時に進める際など、開発環境によって別のブランチを基にすることがある。ブランチの変え忘れに注意。

設定が終わったら、右下の「Create Branch」をクリックするとブランチが作成される。

![image](https://github.com/user-attachments/assets/c7f016b3-6b09-4b37-9803-0d2d3f566bc7)

# 3. VSCodeのセットアップ

ここからはVSCodeで作業する。

Ctrl+Shift+Gを押すか、ボタンをクリックしてソース管理の画面を開く。

![スクリーンショット (1859)](https://github.com/user-attachments/assets/cb9f1f45-6fee-4066-947f-005ca315523d)

変更の右側にある「その他の操作」（3点リーダー）をクリックして、さらに「フェッチ」を押す。すると、現在のリモートリポジトリの状態がローカルリポジトリ（自分のPC側）に反映される。



![スクリーンショット (1861)](https://github.com/user-attachments/assets/5faedf0f-681c-4c14-a338-c45bae274cee)

左下のブランチ名（この画像では`feature/knight-phalanx`）をクリックする。画像のようにブランチの一覧が表示されるので、「origin/（先程のブランチ名）」をクリックする。

先程の画像の場所に戻って「プル」を押す。すると、ファイルが現在の最新に更新される。

![スクリーンショット (1862)](https://github.com/user-attachments/assets/635be4af-5728-4502-9daa-dfa3c177c723)

# 4.開発とコミット

開発を進める。この際、ファイルを追加/削除/移動/名前の変更をした場合は以下の手順を実行する必要がある。

Ctrl+Shift+@もしくは上の「ターミナル」→「新しいターミナル」を開き、「git add -A」と入力してEnter。これでファイルの変更が正常に反映される。

![image](https://github.com/user-attachments/assets/43035195-3464-4c92-a3b3-6710f42bdede)

