Githubを使ってファイル変更をする際の手順をまとめる

## 目次
* [1. Issueを立てる](#1)
* [2. ブランチの作成](#2)
* [3. VSCodeのセットアップ](#3)
* [4. プルリクエストの作成](#4)
* [5. レビューと完了後](#5)
* [6.開発とコミット](#6)

<a id="1"></a>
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

ProjectはIssueの進捗状況をまとめる機能。bug、feature、ideaのうち対応したものを付け、Statusを「開発進行中」にする。

![image](https://github.com/user-attachments/assets/ef7f155a-4bef-467a-bcbb-72832860ea3d)

<a id="2"></a>
# 2. ブランチの作成
※ここではGithubブラウザでの作業手順を示すが、VSCodeから作成することもできる。

作成したIssueの右下にある「Create a branch」をクリックする。

![image](https://github.com/user-attachments/assets/2a4f9fa2-645b-4b25-8b41-91b3233f2a24)

「Branch name」の下にブランチ名を入力する。ブランチ名の頭は機能開発なら `feature/` 、修正なら `fix/` でなければならない。
その後にはGH-[Issue番号]もしくはNO-ISSUEのどちらかを書き、ハイフンを入れて簡単な説明を書く。この際、日本語を使用すると不具合が起きるので使ってはいけない。

例>`feature/GH-754-knight-falcon-slash`


「Branch source」は基本的にそのままでよい。
1.19.4の修正と1.21.1の開発を同時に進める際など、開発環境によって別のブランチを基にすることがある。ブランチの変え忘れに注意。

設定が終わったら、右下の「Create Branch」をクリックするとブランチが作成される。

![image](https://github.com/user-attachments/assets/c7f016b3-6b09-4b37-9803-0d2d3f566bc7)

<a id="3"></a>
# 3. VSCodeのセットアップ

ここからはVSCodeで作業する。

Ctrl+Shift+Gを押すか、ボタンをクリックしてソース管理の画面を開く。

![スクリーンショット (1859)](https://github.com/user-attachments/assets/cb9f1f45-6fee-4066-947f-005ca315523d)

変更の右側にある「その他の操作」（3点リーダー）をクリックして、さらに「フェッチ」を押す。すると、現在のリモートリポジトリの状態がローカルリポジトリ（自分のPC側）に反映される。



![スクリーンショット (1861)](https://github.com/user-attachments/assets/5faedf0f-681c-4c14-a338-c45bae274cee)

左下のブランチ名（この画像では`feature/knight-phalanx`）をクリックする。画像のようにブランチの一覧が表示されるので、「origin/（先程のブランチ名）」をクリックする。

先程の画像の場所に戻って「プル」を押す。すると、ファイルが現在の最新に更新される。

![スクリーンショット (1862)](https://github.com/user-attachments/assets/635be4af-5728-4502-9daa-dfa3c177c723)

<a id="4"></a>
# 4.開発とコミット

開発を進める。この際、ファイルを追加/削除/移動/名前の変更をした場合は以下の手順を実行する必要がある。

Ctrl+Shift+@もしくは上の「ターミナル」→「新しいターミナル」を開き、「`git add -A`」と入力してEnter。これでファイルの変更が正常に反映される。

![image](https://github.com/user-attachments/assets/43035195-3464-4c92-a3b3-6710f42bdede)

開発が終了したら、ソース管理の画面を開いてコミットに使う変更を選んでいく。「1コミット=1要素(1 ロジック)の変更であるべき」なので、それに沿って分割する。
今回は隼斬りだが、`skill:act`以下にあるものと`makeup:skill/act`以下にあるもので二つに分割した。

Exportツールを使用していると差分が多くなるが、これらは一か所に固まっている。一番上/一番下を探せば自分で変更した部分が見つかるだろう。

ファイル名の右端にある+マークを押すと変更がステージされ、コミットに含まれるようになる。間違ったら-マークでステージング解除しよう。1要素に関わるファイルを全てステージしたら、コミットの名前を入力しよう。

コミット名は GH-[Issue番号]（半角スペース）[Add|Delete|Modify|Fix|Refactor|Move]等の動詞の原形（半角スペース） [変更内容]　のようにする。この際の変更内容は日本語で構わない。([参考](https://www.tam-tam.co.jp/tipsnote/program/post16686.html))  ([参考 2](https://note.com/haru_notes/n/n3d9c406e9ac6))

Issue無しでプルリクエストを作成する場合（修正など）、GH-000の部分は「NO-ISSUE」で置き換える。

「コミット」を押すとコミットされる。あとはこれを分割した回数分繰り返すだけ。コミットが全て終了したら、フェッチやプルと同じように「プッシュ」を実行する。これでリモートリポジトリにコミットが反映される。

![image](https://github.com/user-attachments/assets/f03091b5-d2ff-4e9d-8e90-f5ff5db51f0f)

下の画像のようにファイルの冒頭にパスがない場合、#>（リソースパス）のように追加しておこう。リソースパスはフォルダタブ内でファイルを右クリック→「リソースパスをコピー」で取得できる。コミット名は「NO-ISSUE Refactor ファイルヘッダにパスを追加」でよい。

![image](https://github.com/user-attachments/assets/9c6a390a-9a44-4a0a-8b43-9147fd54f6e0)

<a id="5"></a>
# 5. プルリクエストの作成

ここからはブラウザで作業する。

プッシュが終わったら、プルリクエストを作成しよう。Pull requestsのタブを開き、「New pull request」を押す。

![image](https://github.com/user-attachments/assets/251b8cf6-310e-420b-a87d-d17e03f8a114)

compareに変更したブランチを、baseに基となったブランチを設定して「Create pull request」を押す。

![image](https://github.com/user-attachments/assets/a49a2a6b-a7ac-47f8-a216-cf42c3e2dae2)

このような画面になるので、必要事項を説明に沿って記入した上で、Issueのように右側の設定をする。ただし、Projectsを設定すると二重になってしまうので、ここでは触らない。

全て記入し終わったら、下にある「Create pull request」を押せばプルリクエストが作成される。

![image](https://github.com/user-attachments/assets/395f0d6a-763e-4ed1-b998-3577fce3654b)

<a id="6"></a>
# 6. レビューと完了後

プルリクエストを作成したら、担当者がレビューしてくれるのを待つ。重要度が高く急いでレビューしてほしい場合には、「プリーズレビュー」のラベルを付けるとよい。

レビューを待っている状態では、右側にオレンジの丸が表示される。

![image](https://github.com/user-attachments/assets/bdabfe3b-0eb0-4cfa-b125-7d8fbd3128a9)
