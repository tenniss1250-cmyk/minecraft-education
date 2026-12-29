### @hideIteration true
### @hideDone true
### @explicitHints false
# 013 橋が出る空中さんぽ

## ★ じぶんだけの はし

クリア おめでとう！  
ひだりの **論理（ろんり）**・**ループ**・**エージェント** から すきな ブロックを もってきて、  
**きみだけの はし** を かけよう。

そらに むかって あるいて、とちゅうで まがっても いいね。  
「もし … でなければ」が あれば、どこへでも いけるよ！

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    agent.yobu()
    loops.kurikaesu(2, function () {
    })
    if (logic.yuka()) {
    } else {
    }
    if (logic.nanika()) {
    }
    agent.susumu()
    agent.hashi()
    agent.muku(GckMuki.Migi)
    agent.kaeru(GckIro.Hikari)
    agent.ue()
    agent.shita()
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    loops.kurikaesu(10, function () {
        if (logic.yuka()) {
            agent.susumu()
        } else {
            agent.hashi()
        }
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
enum GckIro {
    //% block="ひかる はし"
    Hikari = 169,
    //% block="ダイヤの はし"
    Daiya = 57,
    //% block="エメラルドの はし"
    Emerarudo = 133,
    //% block="しろい はし"
    Shiro = 155,
}
namespace logic {
    //% blockId=gck13_yuka block="したに ゆかが ある" weight=990
    export function yuka(): boolean {
        loops.pause(200)
        return agent.detect(AgentDetection.Block, DOWN)
    }
    //% blockId=gck13_nanika block="まえに ブロックが ある" weight=984
    export function nanika(): boolean {
        loops.pause(200)
        return agent.detect(AgentDetection.Block, FORWARD)
    }
}
namespace loops {
    //% blockId=gck13_kurikaesu block="%kai かい くりかえす" weight=980
    //% kai.min=1 kai.max=40 kai.defl=2
    //% handlerStatement=1
    export function kurikaesu(kai: number, naka: () => void): void {
        const ban = agent.gckBan
        for (let i = 0; i < Math.max(1, Math.min(40, kai)); i++) {
            if (ban != agent.gckBan) return
            naka()
        }
    }
}
namespace agent {
    export let gckBan = 0
    let gckHashi = 169
    //% blockId=gck13_yobu block="ピコを そばに よぶ" weight=895
    export function yobu(): void {
        gckBan += 1
        agent.teleportToPlayer()
    }
    //% blockId=gck13_susumu block="ピコが まえに すすむ" weight=890
    export function susumu(): void {
        agent.move(FORWARD, 1)
    }
    //% blockId=gck13_hashi block="ピコが したに はしを だす" weight=885
    export function hashi(): void {
        loops.pause(200)
        if (agent.detect(AgentDetection.Block, DOWN)) {
            agent.destroy(DOWN)
        } else {
            agent.setItem(gckHashi, 1, 1)
            agent.setSlot(1)
            agent.place(DOWN)
        }
    }
    //% blockId=gck13_muku block="ピコが %muki を むく" weight=880
    export function muku(muki: GckMuki): void {
        if (muki == GckMuki.Migi) {
            agent.turn(TurnDirection.Right)
        } else {
            agent.turn(TurnDirection.Left)
        }
    }
    //% blockId=gck13_kaeru block="はしを %iro に かえる" weight=875
    export function kaeru(iro: GckIro): void {
        gckHashi = iro as number
    }
    //% blockId=gck13_ue block="ピコが うえに あがる" weight=870
    export function ue(): void {
        agent.move(UP, 1)
    }
    //% blockId=gck13_shita block="ピコが したに おりる" weight=865
    export function shita(): void {
        agent.move(DOWN, 1)
    }
}
```
