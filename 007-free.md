### @hideIteration true
### @hideDone true
### @explicitHints false
# 007 宝ほりタイムアタック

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
    agent.susumu(2)
    agent.mawaru(GckMawari.Hidari)
    agent.ue(1)
    agent.shita(1)
    agent.horu()
    agent.hirou()
    agent.oku(GckBlock.Glowstone)
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    agent.susumu(2)
    agent.oku(GckBlock.Glowstone)
})
```

```customts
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
    //% block="せんろ" jres=Block.Rail
    Rail = 66,
    //% block="てつ" jres=Block.IronBlock
    IronBlock = 42,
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
    //% blockId=gck7_yobu block="ピコを そばに よぶ" weight=995
    export function yobu(): void {
        agent.teleportToPlayer()
    }
    //% blockId=gck7_horu block="ピコが まえを ほる" weight=990
    export function horu(): void {
        agent.destroy(FORWARD)
    }
    //% blockId=gck7_hirou block="ピコが おちた ものを ひろう" weight=985
    export function hirou(): void {
        agent.collectAll()
    }
    //% blockId=gck7_susumu block="ピコが まえに %kazu すすむ" weight=980
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function susumu(kazu: number): void {
        agent.move(FORWARD, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck7_mawaru block="ピコが %muki に まわる" weight=975
    export function mawaru(muki: GckMawari): void {
        agent.turn(muki)
    }
    //% blockId=gck7_ue block="ピコが うえに %kazu あがる" weight=970
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function ue(kazu: number): void {
        agent.move(UP, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck7_shita block="ピコが したに %kazu おりる" weight=965
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function shita(kazu: number): void {
        agent.move(DOWN, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck7_oku block="ピコが %mono を まえに おく" weight=960
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=280 mono.fieldOptions.tooltips=true
    export function oku(mono: GckBlock): void {
        agent.setItem(mono, 1, 1)
        agent.setSlot(1)
        agent.place(FORWARD)
    }
}
```
