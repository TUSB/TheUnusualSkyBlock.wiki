| コマンド                          | パーミッションノード                  | 説明 |
|----------------------------------|-------------------------------------|------|
| `alert <message>`                | `bungeecord.command.alert`          | BungeeCordに入っているプレーヤーにメッセージを送ります。これはBungeeCordが読み込んでいるサーバー全てに表示されます。「&」でカラーコードを使用することが出来ます。カラーコードではないが、&hは完全にカスタムメッセージを可能にし、すべてのデフォルトの書式設定を非表示になります。 |
| `alertraw <json>`                | `bungeecord.command.alert`          | BungeeCordに入っているプレーヤーにメッセージを送ります。これはMinecraft JSONフォーマットを使用します。 |
| `bungee`                         | なし                                | 実行しているBungeeCordのバージョンを表示します。 |
| `end`                            | `bungeecord.command.end`            | 全てのプレーヤーの接続を切り、BungeeCordを終了します。 |
| `find <player>`                  | `bungeecord.command.find`           | 選択したユーザーがどのサーバーに居るのかを表示します。 |
| `glist`                          | `bungeecord.command.list`           | BungeeCordに接続しているプレーヤーを表示します。BungeeCordが読み込んでいるサーバーごとに分け、またBungeeCordに接続している総プレーヤーも表示します。 |
| `greload`                        | `bungeecord.command.reload`         | BungeeCordのconfigを再読込します。このコマンドはBukkitのreloadコマンド同様、このコマンドは予期しない動作が発生することがあるため使用を推薦しません。このコマンドでは、BungeeCordのconfig.yml内のserversとlistenersと幾つかのオプションを再読込します。しかしパーミッションとプラグインは再読込しません。 |
| `ip <player>`                    | `bungeecord.command.ip`             | BungeeCordに接続するプレーヤーのIPアドレスを表示します。このコマンドはBukkitプラグインがIPコマンドが存在していると、正しく動作しない時にはBungeeCordのIPコマンドを使用すると良いと思います。 |
| `perms`                          | なし                                | どのグループに入っていて、どんなパーミッションがあるのかを表示します。 |
| `send <player/current/all> <target>` | `bungeecord.command.send`        | 選択したプレーヤーを<target>のサーバーに移動します。「all」を入力するとBungeeCordに接続ししている全てのプレーヤーを選択します。プレーヤー名を入力するとそのプレーヤーを選択します。「current」と入力すると現在居るサーバーのプレーヤーを選択します。 |
| `server [server]`                | `bungeecord.command.server`         | [server]の部分に何も入力しなかった時は、接続可能なサーバーのリストを表示します。[server]の部分にサーバー名を入力すると、選択したサーバーに移動します。 |


参考: https://minecraftjapan.miraheze.org/wiki/%E3%83%84%E3%83%BC%E3%83%AB/BungeeCord