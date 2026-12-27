### @hideIteration true
### @hideDone true
### @explicitHints false
# 009 天空かけのぼり

## ★ じゆうな めいれい

クリア おめでとう！  
ひだりの **エージェント** と **ループ** から すきな ブロックを もってきて、  
**きみだけの かいだん** を つくろう。

3つで 1くみの めいれいを、はこに いれて くりかえすと らくだよ！

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    agent.yobu()
    agent.susumu(2)
    loops.kurikaesu(4, function () {
        agent.oku(GckBlock.Glowstone)
        agent.susumu(1)
        agent.agaru(1)
    })
    agent.mawaru(GckMawari.Hidari)
    agent.okumae(GckBlock.Glowstone)
    agent.oriru(1)
    agent.kowasu()
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    agent.susumu(2)
    loops.kurikaesu(4, function () {
        agent.oku(GckBlock.Glowstone)
        agent.susumu(1)
        agent.agaru(1)
    })
})
```

```customts
enum GckBlock {
    //% block="き" jres=Block.PlanksOak
    PlanksOak = 5,
    //% block="ガラス" jres=Block.Glass
    Glass = 20,
    //% block="ひかる ブロック" jres=Block.Glowstone
    Glowstone = 89,
    //% block="いし" jres=Block.StoneBricks
    StoneBricks = 98,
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
enum GckMawari {
    //% block="みぎ"
    Migi = 3,
    //% block="ひだり"
    Hidari = 2,
}
namespace loops {
    //% blockId=gck9_kurikaesu block="%kai かい くりかえす" weight=990
    //% kai.min=1 kai.max=20 kai.defl=2
    //% handlerStatement=1
    export function kurikaesu(kai: number, naka: () => void): void {
        for (let i = 0; i < Math.max(1, Math.min(20, kai)); i++) naka()
    }
}
namespace agent {
    //% blockId=gck9_yobu block="ピコを そばに よぶ" weight=995
    export function yobu(): void {
        agent.teleportToPlayer()
    }
    //% blockId=gck9_oku block="ピコが %mono を したに おく" weight=990
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=280 mono.fieldOptions.tooltips=true
    export function oku(mono: GckBlock): void {
        agent.setItem(mono, 1, 1)
        agent.setSlot(1)
        agent.place(DOWN)
    }
    //% blockId=gck9_susumu block="ピコが まえに %kazu すすむ" weight=985
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function susumu(kazu: number): void {
        agent.move(FORWARD, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck9_agaru block="ピコが うえに %kazu あがる" weight=980
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function agaru(kazu: number): void {
        agent.move(UP, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck9_mawaru block="ピコが %muki に まわる" weight=975
    export function mawaru(muki: GckMawari): void {
        agent.turn(muki as number)
    }
    //% blockId=gck9_okumae block="ピコが %mono を まえに おく" weight=970
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=280 mono.fieldOptions.tooltips=true
    export function okumae(mono: GckBlock): void {
        agent.setItem(mono, 1, 1)
        agent.setSlot(1)
        agent.place(FORWARD)
    }
    //% blockId=gck9_oriru block="ピコが したに %kazu おりる" weight=965
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function oriru(kazu: number): void {
        agent.move(DOWN, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck9_kowasu block="ピコが まえを こわす" weight=960
    export function kowasu(): void {
        agent.destroy(FORWARD)
    }
}
```
