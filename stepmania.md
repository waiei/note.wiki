# StepManiaネタ

## ミラーボールの描画

もともとは球体を作るサンプルの一発ネタとしてミラーボールを描画してたのでそれなりに汎用性はあります。

事前準備：<br>
* 某パケに収録されているOOO-をゲットしよう。<br>
* [あるいはここ](https://github.com/waiei/note/tree/master/lua/sphere)

使い方
* 必要なのはmodel sphere.luaとmodel lid.lua、model ring.luaの3ファイルです。
* model sphereをLoadActorで呼び出します。
* 第2引数は識別用IDです。数値でも文字列でも構いません。
* 第3引数は大きさや解像度、テクスチャを設定します。
  * よく見るとTextureの指定が必須でした。全然汎用性ないですね。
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

***

次にテクスチャの設定。

パラメータのTexture['File']に画像ファイルパスを指定すればいいわけですが、どういうわけか相対パスを設定しても反映されないのでStepManiaのディレクトリからのパスになります。全然汎用性ないですね。

例えば楽曲内で使用する場合は`GAMESTATE:GetCurrentSong():GetSongDir()..'mirror.png'`、<br>
テーマ内で使用する場合は`THEME:PathG('', 'mirror.png')`といった感じで指定してあげるといい感じになります。

なお、テクスチャ画像のサイズですが、縦・横いずれも2の累乗のサイズにすると綺麗に表示されます。<br>
4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048<br>
ただし、StepManiaのデフォルト設定では2048を超えると自動的に調整されるのでぼやけます。そんなデカい画像使うなって話ですけどね。

次に、UV座標の設定です。テクスチャのどの部分を使うかの設定ですね。

画像ファイルの左を0、右を1、上を0、下を1として、どの範囲を使うか左、上、右、下の順で設定します。<br>
デフォルト（`{}`だけ指定した場合）は`{0, 0, 1, 1}`となります。

```LUA
LoadActor('model sphere', 'ID', {
    Resolution = 20,
    Texture = {
        File = GAMESTATE:GetCurrentSong():GetSongDir()..'mirror.png',
        Uv = {0.5, 0.8, 0.6, 1.0}    -- UV座標（左、上、右、下）
    }
})
```
![](https://raw.githubusercontent.com/waiei/note/master/img/stepmania_mirror_03.png)
※画像の黄色い枠の部分が使用される

![](https://raw.githubusercontent.com/waiei/note/master/img/stepmania_mirror_04.png)

あれ…Xの切り取りおかしいような…（バグです）

修正したんでこっちのmodel ringを使用してください。<br>
https://github.com/waiei/note/tree/master/lua/sphere

![](https://raw.githubusercontent.com/waiei/note/master/img/stepmania_mirror_05.png)

はい、バッチリ。