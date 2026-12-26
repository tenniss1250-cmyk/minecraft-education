### @hideIteration true
### @hideDone true
# 002 魔法の呪文を使おう

## ルナの まほうの ほん

**はじめは そのまま ▶！**  
ゲームで **T → m → Enter** 。

つぎは きんの えを おして、つかいたい まほうを えらぼう。

**ひかり**　きんの ブロック  
**こおり**　ダイヤモンドの ブロック  
**はな**　エメラルドの ブロック

**0、0、3** は そのままだよ。

えを かえたら もういちど **▶** 。  
あおい マスで **T → m → Enter** ！

```ghost
player.onChat("m", function () {
    blocks.place(GOLD_BLOCK, pos(0, 0, 3))
})
```

```template
player.onChat("m", function () {
    blocks.place(GOLD_BLOCK, pos(0, 0, 3))
})
```
