### @hideIteration true
### @hideDone true
### @explicitHints false
# 008 長い線路を建設せよ

## ★ じぶんだけの せんろ

クリア おめでとう！  
**ループ** と **エージェント** から すきな ブロックを もってきて、  
**ながい ながい せんろ** を しこう。

かいすうは **20** まで。はこを 2つ つなげると、もっと ながくなるよ。  
しけたら **トロッコ** を おいて、のってみよう！

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    agent.yobu()
    agent.ue(1)
    loops.kurikaesu(10, function () {
        agent.susumu(1)
        agent.senro()
    })
    agent.mawaru(GckMawari.Migi)
    agent.akarimae()
    agent.kowasu()
})
```

```template
player.onChat("run", function () {
    agent.yobu()
    agent.ue(1)
    loops.kurikaesu(10, function () {
        agent.susumu(1)
        agent.senro()
    })
})
```

```customts
enum GckMawari {
    //% block="みぎ"
    Migi = 3,
    //% block="ひだり"
    Hidari = 2,
}
namespace loops {
    //% blockId=gck8_kurikaesu block="%kai かい くりかえす" weight=990
    //% kai.min=1 kai.max=20 kai.defl=2
    //% handlerStatement=1
    export function kurikaesu(kai: number, naka: () => void): void {
        for (let i = 0; i < Math.max(1, Math.min(20, kai)); i++) naka()
    }
}
namespace agent {
    //% blockId=gck8_yobu block="ピコを そばに よぶ" weight=995
    export function yobu(): void {
        agent.teleportToPlayer()
        agent.setItem(66, 64, 1)
        agent.setItem(89, 64, 2)
    }
    //% blockId=gck8_senro block="ピコが せんろを したに おく" weight=990
    export function senro(): void {
        agent.setSlot(1)
        agent.place(DOWN)
    }
    //% blockId=gck8_kowasu block="ピコが まえを こわす" weight=985
    export function kowasu(): void {
        agent.destroy(FORWARD)
    }
    //% blockId=gck8_susumu block="ピコが まえに %kazu すすむ" weight=980
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function susumu(kazu: number): void {
        agent.move(FORWARD, Math.max(1, Math.min(9, kazu)))
    }
    //% blockId=gck8_mawaru block="ピコが %muki に まわる" weight=975
    export function mawaru(muki: GckMawari): void {
        agent.turn(muki as number)
    }
    //% blockId=gck8_akarimae block="ピコが あかりを まえに おく" weight=970
    export function akarimae(): void {
        agent.setSlot(2)
        agent.place(FORWARD)
    }
    //% blockId=gck8_ue block="ピコが うえに %kazu あがる" weight=965
    //% kazu.min=1 kazu.max=9 kazu.defl=1
    export function ue(kazu: number): void {
        agent.move(UP, Math.max(1, Math.min(9, kazu)))
    }
}
```
