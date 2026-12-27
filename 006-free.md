### @hideIteration true
### @hideDone true
### @explicitHints false
# 006 壊れた橋を修復せよ

## ★ じぶんだけの はし

クリア おめでとう！  
ひだりの **エージェント** から すきな ブロックを もってきて、  
**きみだけの はし** を つくろう。

たとえば「したに おく → まえに 1 すすむ」を  
つなげて いくと、みちが のびていくよ！

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    agent.yobu()
    agent.mae(1)
    agent.oku(GckBlock.Glowstone, GckDoko.Shita)
    agent.ushiro(1)
    agent.mawaru(GckMawari.Migi)
    agent.ue(1)
    agent.shita(1)
    agent.kowasu()
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    agent.mae(1)
    agent.oku(GckBlock.Glowstone, GckDoko.Shita)
})
```

```customts
enum GckBlock {
    //% block="き" jres=Block.PlanksOak
    PlanksOak = 5,
    //% block="いし" jres=Block.StoneBricks
    StoneBricks = 98,
    //% block="ひかる ブロック" jres=Block.Glowstone
    Glowstone = 89,
    //% block="ガラス" jres=Block.Glass
    Glass = 20,
    //% block="ダイヤ" jres=Block.DiamondBlock
    DiamondBlock = 57,
    //% block="きん" jres=Block.GoldBlock
    GoldBlock = 41,
    //% block="こおり" jres=Block.Ice
    Ice = 79,
    //% block="スライム" jres=Block.SlimeBlock
    SlimeBlock = 165,
    //% block="かぼちゃ" jres=Block.Pumpkin
    Pumpkin = 86,
    //% block="ほんだな" jres=Block.Bookshelf
    Bookshelf = 47,
    //% block="あかい ようもう" jres=Block.RedWool
    RedWool = 917539,
    //% block="あおい ようもう" jres=Block.BlueWool
    BlueWool = 720931,
}
enum GckDoko {
    //% block="したに"
    Shita = 5,
    //% block="まえに"
    Mae = 0,
    //% block="うしろに"
    Ushiro = 1,
    //% block="うえに"
    Ue = 4,
}
enum GckMawari {
    //% block="みぎ"
    Migi = 3,
    //% block="ひだり"
    Hidari = 2,
}
namespace agent {
    //% blockId=gck6_yobu block="ピコを そばに よぶ" weight=995
    export function yobu(): void {
        agent.teleportToPlayer()
    }
    //% blockId=gck6_oku block="ピコが %mono を %doko おく" weight=990
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=280 mono.fieldOptions.tooltips=true
    export function oku(mono: GckBlock, doko: GckDoko): void {
        agent.setItem(mono, 1, 1)
        agent.setSlot(1)
        agent.place(doko as number)
    }
    //% blockId=gck6_mae block="ピコが まえに %kazu すすむ" weight=985
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function mae(kazu: number): void {
        agent.move(FORWARD, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck6_ushiro block="ピコが うしろに %kazu さがる" weight=980
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function ushiro(kazu: number): void {
        agent.move(BACK, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck6_mawaru block="ピコが %muki に まわる" weight=975
    export function mawaru(muki: GckMawari): void {
        agent.turn(muki as number)
    }
    //% blockId=gck6_ue block="ピコが うえに %kazu あがる" weight=970
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function ue(kazu: number): void {
        agent.move(UP, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck6_shita block="ピコが したに %kazu おりる" weight=965
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function shita(kazu: number): void {
        agent.move(DOWN, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck6_kowasu block="ピコが まえを こわす" weight=960
    export function kowasu(): void {
        agent.destroy(FORWARD)
    }
}
```
