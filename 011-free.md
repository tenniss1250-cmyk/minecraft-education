### @hideIteration true
### @hideDone true
### @explicitHints false
# 011 壁を発見するまで進め

## ★ じぶんだけの めいろ

クリア おめでとう！  
ひだりの **ループ** と **エージェント** から すきな ブロックを もってきて、  
**きみだけの めいろ** を つくろう。

ブロックを ならべて かべを つくって、  
ピコに「かべに あたるまで」すすんで もらうのも いいね！

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    agent.yobu()
    loops.kabe(function () {
    })
    loops.nai(GckDoko.Migi, function () {
    })
    loops.kurikaesu(2, function () {
    })
    agent.susumu()
    agent.muku(GckMuki.Migi)
    agent.oku(GckBlock.StoneBricks)
    agent.ue()
    agent.shita()
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    agent.ue()
    loops.kurikaesu(4, function () {
        loops.kurikaesu(5, function () {
            agent.oku(GckBlock.StoneBricks)
            agent.susumu()
        })
        agent.muku(GckMuki.Migi)
    })
})
```

```customts
enum GckMuki {
    //% block="みぎ"
    Migi = 0,
    //% block="ひだり"
    Hidari = 1,
}
enum GckBlock {
    //% block="ひかる ブロック" jres=Block.Glowstone
    Glowstone = 89,
    //% block="きん" jres=Block.GoldBlock
    GoldBlock = 41,
    //% block="ダイヤ" jres=Block.DiamondBlock
    DiamondBlock = 57,
    //% block="こおり" jres=Block.Ice
    Ice = 79,
    //% block="き" jres=Block.PlanksOak
    PlanksOak = 5,
    //% block="いし" jres=Block.StoneBricks
    StoneBricks = 98,
    //% block="ガラス" jres=Block.Glass
    Glass = 20,
    //% block="こけの いし" jres=Block.MossStone
    MossStone = 48,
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
    //% block="みぎ"
    Migi = 3,
    //% block="ひだり"
    Hidari = 2,
}
namespace loops {
    //% blockId=gck11_kabe block="かべに あたるまで くりかえす" weight=990
    //% handlerStatement=1
    export function kabe(naka: () => void): void {
        for (let i = 0; i < 30; i++) {
            loops.pause(200)
            if (agent.detect(AgentDetection.Block, FORWARD)) break
            naka()
        }
    }
    //% blockId=gck11_nai block="%doko の かべが なくなるまで くりかえす" weight=985
    //% handlerStatement=1
    export function nai(doko: GckDoko, naka: () => void): void {
        for (let i = 0; i < 30; i++) {
            loops.pause(200)
            if (!(agent.detect(AgentDetection.Block, doko as number))) break
            naka()
        }
    }
    //% blockId=gck11_kurikaesu block="%kai かい くりかえす" weight=980
    //% kai.min=1 kai.max=20 kai.defl=2
    //% handlerStatement=1
    export function kurikaesu(kai: number, naka: () => void): void {
        for (let i = 0; i < Math.max(1, Math.min(20, kai)); i++) naka()
    }
}
namespace agent {
    //% blockId=gck11_yobu block="ピコを そばに よぶ" weight=895
    export function yobu(): void {
        agent.teleportToPlayer()
    }
    //% blockId=gck11_susumu block="ピコが まえに すすむ" weight=890
    export function susumu(): void {
        agent.move(FORWARD, 1)
    }
    //% blockId=gck11_muku block="ピコが %muki を むく" weight=885
    export function muku(muki: GckMuki): void {
        if (muki == GckMuki.Migi) {
            agent.turn(TurnDirection.Right)
        } else {
            agent.turn(TurnDirection.Left)
        }
    }
    //% blockId=gck11_oku block="ピコが %mono を したに おく" weight=880
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=320 mono.fieldOptions.tooltips=true
    export function oku(mono: GckBlock): void {
        agent.setItem(mono, 1, 1)
        agent.setSlot(1)
        agent.place(DOWN)
    }
    //% blockId=gck11_ue block="ピコが うえに あがる" weight=875
    export function ue(): void {
        agent.move(UP, 1)
    }
    //% blockId=gck11_shita block="ピコが したに おりる" weight=870
    export function shita(): void {
        agent.move(DOWN, 1)
    }
}
```
