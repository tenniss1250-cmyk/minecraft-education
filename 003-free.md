### @hideIteration true
### @hideDone true
### @explicitHints false
# 003 相棒ロボットを召喚せよ

## ★ じゆうな めいれい

クリア おめでとう！  
ひだりから すきな ブロックを もってきて、  
**きみだけの めいれい** を つくろう。

うえから じゅんばんに うごくよ。  
おなじ ブロックを なんかいも つかって いいよ！

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    agent.yobu()
    agent.ugoku(GckMuki.Mae, 3)
    agent.mawaru(GckMawari.Hidari)
    agent.kowasu()
    agent.oku(GckBlock.Glowstone)
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    agent.ugoku(GckMuki.Mae, 3)
    agent.oku(GckBlock.Glowstone)
})
```

```customts
enum GckMuki {
    //% block="まえ"
    Mae = 0,
    //% block="みぎ"
    Migi = 3,
    //% block="ひだり"
    Hidari = 2,
    //% block="うえ"
    Ue = 4,
    //% block="した"
    Shita = 5,
    //% block="うしろ"
    Ushiro = 1,
}
enum GckMawari {
    //% block="みぎ"
    Migi = 3,
    //% block="ひだり"
    Hidari = 2,
}
enum GckBlock {
    //% block="き" jres=Block.PlanksOak
    PlanksOak = 5,
    //% block="いし" jres=Block.StoneBricks
    StoneBricks = 98,
    //% block="ガラス" jres=Block.Glass
    Glass = 20,
    //% block="ひかる ブロック" jres=Block.Glowstone
    Glowstone = 89,
    //% block="かぼちゃ" jres=Block.Pumpkin
    Pumpkin = 86,
    //% block="ほんだな" jres=Block.Bookshelf
    Bookshelf = 47,
    //% block="ダイヤ" jres=Block.DiamondBlock
    DiamondBlock = 57,
    //% block="きん" jres=Block.GoldBlock
    GoldBlock = 41,
    //% block="スライム" jres=Block.SlimeBlock
    SlimeBlock = 165,
    //% block="こおり" jres=Block.Ice
    Ice = 79,
    //% block="あかい ようもう" jres=Block.RedWool
    RedWool = 917539,
    //% block="あおい ようもう" jres=Block.BlueWool
    BlueWool = 720931,
}
namespace agent {
    //% blockId=gck3_yobu block="ピコを そばに よぶ" weight=995
    export function yobu(): void {
        agent.teleportToPlayer()
    }
    //% blockId=gck3_ugoku block="ピコが %muki に %kazu うごく" weight=990
    //% kazu.min=1 kazu.max=10 kazu.defl=3
    export function ugoku(muki: GckMuki, kazu: number): void {
        agent.move(muki, kazu)
    }
    //% blockId=gck3_mawaru block="ピコが %muki に まわる" weight=985
    export function mawaru(muki: GckMawari): void {
        agent.turn(muki)
    }
    //% blockId=gck3_kowasu block="ピコが まえを こわす" weight=980
    export function kowasu(): void {
        agent.destroy(FORWARD)
    }
    //% blockId=gck3_oku block="ピコが %mono を まえに おく" weight=975
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=280 mono.fieldOptions.tooltips=true
    export function oku(mono: GckBlock): void {
        agent.setItem(mono, 1, 1)
        agent.setSlot(1)
        agent.place(FORWARD)
    }
}
```
