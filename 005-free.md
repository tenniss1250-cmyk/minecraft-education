### @hideIteration true
### @hideDone true
### @explicitHints false
# 005 迷路から脱出せよ

## ★ じゆうな めいれい

クリア おめでとう！  
ひだりから すきな ブロックを もってきて、  
**きみだけの めいれい** を つくろう。

うえから じゅんばんに うごくよ。  
おなじ ブロックを なんかいも つかって いいよ！

**ちょうせん:** ピコに ブロックを おいてもらって、じぶんの めいろを つくろう。

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    agent.yobu()
    agent.mae(3)
    agent.ushiro(1)
    agent.mawaru(GckMawari.Hidari)
    agent.ue(1)
    agent.shita(1)
    agent.kowasu()
    agent.oku(GckBlock.Glowstone)
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    agent.mae(3)
    agent.mawaru(GckMawari.Hidari)
    agent.oku(GckBlock.Glowstone)
})
```

```customts
enum GckMawari {
    //% block="みぎ"
    Migi = 0,
    //% block="ひだり"
    Hidari = 1,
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
    //% block="こけの いし" jres=Block.MossStone
    MossStone = 48,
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
    //% blockId=gck5_yobu block="ピコを そばに よぶ" weight=995
    export function yobu(): void {
        agent.teleportToPlayer()
    }
    //% blockId=gck5_mae block="ピコが まえに %kazu すすむ" weight=990
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function mae(kazu: number): void {
        agent.move(FORWARD, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck5_mawaru block="ピコが %muki に まわる" weight=985
    export function mawaru(muki: GckMawari): void {
        if (muki == GckMawari.Migi) {
            agent.turn(TurnDirection.Right)
        } else {
            agent.turn(TurnDirection.Left)
        }
    }
    //% blockId=gck5_ushiro block="ピコが うしろに %kazu さがる" weight=980
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function ushiro(kazu: number): void {
        agent.move(BACK, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck5_ue block="ピコが うえに %kazu あがる" weight=975
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function ue(kazu: number): void {
        agent.move(UP, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck5_shita block="ピコが したに %kazu おりる" weight=970
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function shita(kazu: number): void {
        agent.move(DOWN, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck5_kowasu block="ピコが まえを こわす" weight=965
    export function kowasu(): void {
        agent.destroy(FORWARD)
    }
    //% blockId=gck5_oku block="ピコが %mono を まえに おく" weight=960
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=280 mono.fieldOptions.tooltips=true
    export function oku(mono: GckBlock): void {
        agent.setItem(mono, 1, 1)
        agent.setSlot(1)
        agent.place(FORWARD)
    }
}
```
