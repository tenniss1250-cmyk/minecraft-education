### @hideIteration true
### @hideDone true
### @explicitHints false
# 012 障害物を発見せよ

## ★ じぶんだけの そらの みち

クリア おめでとう！  
ひだりの **論理（ろんり）**・**ループ**・**エージェント** から すきな ブロックを もってきて、  
**きみだけの そらの みち** を つくろう。

ブロックを ならべて コースを つくって、  
ピコに「もし」で しらべながら すすんで もらうのも いいね！

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    agent.yobu()
    loops.kurikaesu(2, function () {
    })
    logic.iwa(function () {
    })
    agent.susumu()
    agent.muku(GckMuki.Migi)
    agent.yoko(GckMuki.Migi)
    agent.kowasu()
    agent.oku(GckBlock.Glass)
    agent.ue()
    agent.shita()
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    agent.ue()
    loops.kurikaesu(10, function () {
        agent.oku(GckBlock.Glass)
        agent.susumu()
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
namespace logic {
    //% blockId=gck12_iwa block="もし まえに ブロックが あったら" weight=990
    //% handlerStatement=1
    export function iwa(naka: () => void): void {
        loops.pause(200)
        if (agent.detect(AgentDetection.Block, FORWARD)) naka()
    }
}
namespace loops {
    //% blockId=gck12_kurikaesu block="%kai かい くりかえす" weight=980
    //% kai.min=1 kai.max=30 kai.defl=2
    //% handlerStatement=1
    export function kurikaesu(kai: number, naka: () => void): void {
        for (let i = 0; i < Math.max(1, Math.min(30, kai)); i++) naka()
    }
}
namespace agent {
    //% blockId=gck12_yobu block="ピコを そばに よぶ" weight=895
    export function yobu(): void {
        agent.teleportToPlayer()
    }
    //% blockId=gck12_susumu block="ピコが まえに すすむ" weight=890
    export function susumu(): void {
        agent.move(FORWARD, 1)
    }
    //% blockId=gck12_muku block="ピコが %muki を むく" weight=885
    export function muku(muki: GckMuki): void {
        if (muki == GckMuki.Migi) {
            agent.turn(TurnDirection.Right)
        } else {
            agent.turn(TurnDirection.Left)
        }
    }
    //% blockId=gck12_yoko block="ピコが %muki に 1マス うごく" weight=880
    export function yoko(muki: GckMuki): void {
        if (muki == GckMuki.Migi) {
            agent.move(RIGHT, 1)
        } else {
            agent.move(LEFT, 1)
        }
    }
    //% blockId=gck12_kowasu block="ピコが まえを こわす" weight=875
    export function kowasu(): void {
        agent.destroy(FORWARD)
    }
    //% blockId=gck12_oku block="ピコが %mono を したに おく" weight=870
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=320 mono.fieldOptions.tooltips=true
    export function oku(mono: GckBlock): void {
        agent.setItem(mono, 1, 1)
        agent.setSlot(1)
        agent.place(DOWN)
    }
    //% blockId=gck12_ue block="ピコが うえに あがる" weight=865
    export function ue(): void {
        agent.move(UP, 1)
    }
    //% blockId=gck12_shita block="ピコが したに おりる" weight=860
    export function shita(): void {
        agent.move(DOWN, 1)
    }
}
```
