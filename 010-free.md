### @hideIteration true
### @hideDone true
### @explicitHints false
# 010 巨大農場を作ろう

## ★ じぶんだけの のうじょう

クリア おめでとう！  
ひだりの **ループ** と **エージェント** から すきな ブロックを もってきて、  
**きみだけの はたけ** を つくろう。

さくもつや かずを かえると、もようも できるよ。  
ひろい ところで となえてね！

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    loops.kurikaesu(2, function () {
    })
    agent.yobu()
    agent.ueru(GckSakumotsu.Pumpkin)
    agent.susumu(1)
    agent.modoru(1)
    agent.yoko(GckYoko.Migi, 1)
    agent.ue(1)
    agent.shita(1)
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    agent.ue(1)
    loops.kurikaesu(3, function () {
        loops.kurikaesu(5, function () {
            agent.ueru(GckSakumotsu.Pumpkin)
            agent.susumu(1)
        })
        agent.modoru(5)
        agent.yoko(GckYoko.Migi, 1)
    })
})
```

```customts
enum GckSakumotsu {
    //% block="かぼちゃ" jres=Block.Pumpkin
    Pumpkin = 86,
    //% block="すいか" jres=Block.MelonBlock
    MelonBlock = 103,
    //% block="ほしくさ" jres=Block.HayBlock
    HayBlock = 170,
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
    //% block="ほんだな" jres=Block.Bookshelf
    Bookshelf = 47,
    //% block="あかい ようもう" jres=Block.RedWool
    RedWool = 917539,
    //% block="あおい ようもう" jres=Block.BlueWool
    BlueWool = 720931,
}
enum GckYoko {
    //% block="みぎに"
    Migi = 3,
    //% block="ひだりに"
    Hidari = 2,
}
namespace loops {
    //% blockId=gck10_kurikaesu block="%kai かい くりかえす" weight=990
    //% kai.min=1 kai.max=20 kai.defl=2
    //% handlerStatement=1
    export function kurikaesu(kai: number, naka: () => void): void {
        for (let i = 0; i < Math.max(1, Math.min(20, kai)); i++) naka()
    }
}
namespace agent {
    let ima = 0
    let nokori = 0
    //% blockId=gck10_yobu block="ピコを そばに よぶ" weight=895
    export function yobu(): void {
        ima = 0
        agent.teleportToPlayer()
    }
    //% blockId=gck10_ueru block="ピコが %mono を したに うえる" weight=890
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=320 mono.fieldOptions.tooltips=true
    export function ueru(mono: GckSakumotsu): void {
        if (ima != (mono as number) || nokori < 1) {
            agent.setItem(mono, 64, 1)
            agent.setSlot(1)
            ima = mono as number
            nokori = 60
        }
        agent.place(DOWN)
        nokori -= 1
    }
    //% blockId=gck10_susumu block="ピコが まえに %kazu すすむ" weight=885
    //% kazu.min=1 kazu.max=20 kazu.defl=1
    export function susumu(kazu: number): void {
        agent.move(FORWARD, Math.max(1, Math.min(20, kazu)))
    }
    //% blockId=gck10_modoru block="ピコが うしろに %kazu もどる" weight=880
    //% kazu.min=1 kazu.max=20 kazu.defl=1
    export function modoru(kazu: number): void {
        agent.move(BACK, Math.max(1, Math.min(20, kazu)))
    }
    //% blockId=gck10_yoko block="ピコが %muki %kazu うごく" weight=875
    //% kazu.min=1 kazu.max=20 kazu.defl=1
    export function yoko(muki: GckYoko, kazu: number): void {
        agent.move(muki as number, Math.max(1, Math.min(20, kazu)))
    }
    //% blockId=gck10_ue block="ピコが うえに %kazu あがる" weight=870
    //% kazu.min=1 kazu.max=20 kazu.defl=1
    export function ue(kazu: number): void {
        agent.move(UP, Math.max(1, Math.min(20, kazu)))
    }
    //% blockId=gck10_shita block="ピコが したに %kazu おりる" weight=865
    //% kazu.min=1 kazu.max=20 kazu.defl=1
    export function shita(kazu: number): void {
        agent.move(DOWN, Math.max(1, Math.min(20, kazu)))
    }
}
```
