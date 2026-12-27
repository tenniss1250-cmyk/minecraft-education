### @hideIteration true
### @hideDone true
### @explicitHints false
# 002 魔法の呪文を使おう

## ★ じゆうな まほう

クリア おめでとう！  
ひだりから すきな ブロックを もってきて、  
**じぶんだけの まほう** を つくろう。

ブロックも、どうぶつも、すうじも かえてみよう！

**となえかた**  
みぎしたの **▶** → ゲームで **T** → **run** → **Enter**

```ghost
player.onChat("run", function () {
    blocks.oku(GckBlock.Glowstone, blocks.basho(0, 0, 4))
    mobs.yobu(GckAnimal.Chicken, blocks.basho(0, 0, 4))
    mobs.fuwafuwa(5)
    gameplay.title(mobs.target(LOCAL_PLAYER), "まほう！", "")
    gameplay.setWeather(RAIN)
    gameplay.timeSet(gameplay.time(DAY))
})
```

```template
player.onChat("run", function () {
    blocks.oku(GckBlock.Glowstone, blocks.basho(0, 0, 4))
    mobs.yobu(GckAnimal.Chicken, blocks.basho(0, 0, 4))
})
```

```customts
namespace blocks {
    //% blockId=gck_basho block="~%x|~%y|~%z" blockHidden=true color=#69B090
    //% x.defl=0 y.defl=0 z.defl=4
    export function basho(x: number, y: number, z: number): Position {
        return pos(x, y, z)
    }
}
namespace mobs {
    //% blockId=gck_fuwafuwa block="ふわふわ うかぶ %byou びょう" weight=990
    //% byou.min=1 byou.max=20 byou.defl=5
    export function fuwafuwa(byou: number): void {
        mobs.applyEffect(LEVITATION, mobs.target(LOCAL_PLAYER), byou, 3)
    }
}
enum GckBlock {
    //% block="ひかる ブロック" jres=Block.Glowstone
    Glowstone = 89,
    //% block="かぼちゃ" jres=Block.Pumpkin
    Pumpkin = 86,
    //% block="こおり" jres=Block.Ice
    Ice = 79,
    //% block="ケーキ" jres=Block.Cake
    Cake = 92,
    //% block="ほんだな" jres=Block.Bookshelf
    Bookshelf = 47,
    //% block="ガラス" jres=Block.Glass
    Glass = 20,
    //% block="ダイヤ" jres=Block.DiamondBlock
    DiamondBlock = 57,
    //% block="きん" jres=Block.GoldBlock
    GoldBlock = 41,
    //% block="スライム" jres=Block.SlimeBlock
    SlimeBlock = 165,
    //% block="はちみつ" jres=Block.HoneyBlock
    HoneyBlock = 731,
    //% block="あかい ようもう" jres=Block.RedWool
    RedWool = 917539,
    //% block="あおい ようもう" jres=Block.BlueWool
    BlueWool = 720931,
}
namespace blocks {
    //% blockId=gck_oku block="%mono を %basho に おく" weight=1000
    //% mono.fieldEditor="gridpicker" mono.fieldOptions.columns=4 mono.fieldOptions.width=280 mono.fieldOptions.tooltips=true
    //% basho.shadow=gck_basho
    export function oku(mono: GckBlock, basho: Position): void {
        blocks.place(mono, basho)
    }
}
enum GckAnimal {
    //% block="にわとり" jres=AnimalMob.Chicken
    Chicken = 10,
    //% block="ぶた" jres=AnimalMob.Pig
    Pig = 12,
    //% block="うし" jres=AnimalMob.Cow
    Cow = 11,
    //% block="ひつじ" jres=AnimalMob.Sheep
    Sheep = 13,
    //% block="うさぎ" jres=AnimalMob.Rabbit
    Rabbit = 18,
    //% block="ねこ" jres=AnimalMob.Cat
    Cat = 75,
    //% block="おおかみ" jres=AnimalMob.Wolf
    Wolf = 14,
    //% block="きつね" jres=AnimalMob.Fox
    Fox = 121,
    //% block="パンダ" jres=AnimalMob.Panda
    Panda = 113,
    //% block="うま" jres=AnimalMob.Horse
    Horse = 23,
    //% block="オウム" jres=AnimalMob.Parrot
    Parrot = 30,
    //% block="はち" jres=AnimalMob.Bee
    Bee = 122,
}
namespace mobs {
    //% blockId=gck_yobu block="%tomo を %basho に よぶ" weight=1000
    //% tomo.fieldEditor="gridpicker" tomo.fieldOptions.columns=4 tomo.fieldOptions.width=280 tomo.fieldOptions.tooltips=true
    //% basho.shadow=gck_basho
    export function yobu(tomo: GckAnimal, basho: Position): void {
        mobs.spawn(tomo, basho)
    }
}
```
