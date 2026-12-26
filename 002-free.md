### @hideIteration true
### @hideDone true
### @explicitHints false
# 002 魔法の呪文を使おう

## ★ じゆうな まほう

クリア おめでとう！  
すきな ブロックを つなげて、  
**じぶんだけの まほう** を つくろう。

**run** … ひかりと ともだち  
**sora** … そらを とぶ

なまえも、ブロックも、どうぶつも かえてみよう！

**となえかた**  
**▶** → **T** → じゅもんの なまえ → **Enter**

```ghost
player.onChat("run", function () {
    blocks.place(GLOWSTONE, pos(0, 0, 4))
    mobs.spawn(mobs.animal(CHICKEN), pos(0, 0, 4))
    mobs.applyEffect(LEVITATION, mobs.target(LOCAL_PLAYER), 5, 3)
    gameplay.title(mobs.target(LOCAL_PLAYER), "まほう！", "")
    gameplay.setWeather(RAIN)
    gameplay.timeSet(gameplay.time(DAY))
})
```

```template
player.onChat("run", function () {
    blocks.place(GLOWSTONE, pos(0, 0, 4))
    mobs.spawn(mobs.animal(CHICKEN), pos(0, 0, 4))
})
player.onChat("sora", function () {
    mobs.applyEffect(LEVITATION, mobs.target(LOCAL_PLAYER), 10, 3)
})
```
