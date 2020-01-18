# StepManiaネタ

## ミラーボールの描画

もともとは球体を作るサンプルの一発ネタとしてミラーボールを描画してたのでそれなりに汎用性はあります。

事前準備：某パケに収録されているOOO-をゲットしよう。

使い方
* 必要なのはmodel sphere.luaとmodel lid.lua、model ring.luaの3ファイルです。
* 'model sphere'をLoadActorで呼び出します。
* 第2引数は識別用IDです。数値でも文字列でも構いません。
* 第3引数は大きさや解像度、テクスチャを設定します。
  * よく見るとTextureが必須でした。全然汎用性ないですね。
```LUA
LoadActor('model sphere', 'ID', {Texture = {File = GAMESTATE:GetCurrentSong():GetSongDir()..'mirror.png',Uv = {}}})
```
見づらいんでテーブルを改行します。
```LUA
LoadActor('model sphere', 'ID', {
    Texture = {
        File = GAMESTATE:GetCurrentSong():GetSongDir()..'mirror.png',
        Uv = {}
    }
})
```
はい、見やすい。
これで次のような物体が表示されます。

![](https://raw.githubusercontent.com/waiei/note/master/img/stepmania_mirror_01.png)

ミラー…ボール…？


はい、球体表示といっても実際はmodel ring.luaで筒状の物体を上下の口の大きさを変えて縦に並べているだけなのできれいな円にしようとすればするほど処理が重くなります。

というわけで、デフォルトは解像度レベル8（4段階の角度が付く）設定になっています。

解像度の値を大きく設定することできれいな球体になります。
とはいえ、あまり大きくしたところでパッと見わからないので、そこまで大きくする必要はないと思います。

```LUA
LoadActor('model sphere', 'ID', {
    Resolution = 20,    -- 解像度
    Texture = {
        File = GAMESTATE:GetCurrentSong():GetSongDir()..'mirror.png',
        Uv = {}
    }
})
```
![](https://raw.githubusercontent.com/waiei/note/master/img/stepmania_mirror_02.png)

はいキレイ！