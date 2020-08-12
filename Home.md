Welcome to the aria wiki!

Aria is a discord game bot. You can battle with another people by using spell.

# Support

# Invite your Server

Use [this invite](https://discord.com/api/oauth2/authorize?client_id=741807660894257284&permissions=388160&scope=bot) to Invite your server!

# Updates

# Spell Commands

## 注意点

呪文の発動に誤字などで失敗すると、`aria command`からやり直しになります。

## Start aria spell

`aria command` 呪文の開始

## Generate element

`generate (属性) element` 属性を持った物質を生成します。
`generate element` 属性を持たない物質を生成します。

### 属性一覧

- flame -> 炎
- water -> 水
- earth -> 自然
- light -> 光
- umbra -> 闇

## 魔法の形を変える

`change element (種類)`

### 種類一覧

- spear -> 槍: `attack 20 defense 10`
- sword -> 剣: `attack 10 defense 20`
- rod -> 杖: `attack 15 defense 15`
- wall -> 壁: `attack 2 defense 30`
- bow -> 矢: `attack 5 defense 5`

## その他のコマンド

`enhance element (attack|defence)` 攻撃/防御を上げる。この値は1から始まり、１回使うごとに0.0~1.0の間の値がランダムでプラスされる。最後にこの値が攻撃力/防御力に掛け算される。

`copy element (個数)` 攻撃/防御するエレメントの個数を増やす。このコマンドで消費されるMPは`個数 ^ 2.9`。

`burst element` 5回まで発動でき、これを発動すると1回につき魔法の発動時間が1秒速くなる。

随時追加中！

## 魔法発動コマンド

`discharge`か`execute`