# Pixel Aquarium

A quiet pixel-art aquarium for the right sidebar of [Orca](https://github.com/stablyai/orca).

![Pixel Aquarium](images/cover.png)

## What it shows

- Small fish of several kinds, including a neon school and a puffer that sometimes inflates
- A jellyfish, a seahorse, a crab, and an octopus that slowly changes colour
- A sea turtle and an orca that swim through from time to time
- Swaying seaweed, bubbles, light rays, and a treasure chest that opens now and then

Click the water to drop food, and the fish swim over to eat it.

It is only scenery: the animals do not stand for your agents, and nothing in the tank reports their status.

The tank redraws to fit the panel. It runs at up to 18 frames per second and stops drawing while its page is hidden.

![The aquarium at three panel widths](images/screenshot-sidebar.png)

## Install

Needs Orca 1.4.246 or newer.

```sh
orca plugin install splaika/orca-aquarium
```

Orca asks for your approval because the plugin adds a panel that runs code. After that, open **Pixel Aquarium** (star icon) in the right sidebar.

## What it accesses

Nothing outside its own panel. It requests no Orca capabilities, makes no network requests, does not read or write your files, stores no data, and does not read your agents or terminals. The panel is one HTML page and one plain JavaScript file in [`panel/`](panel).

All the artwork was made for this plugin and is drawn in code.

## 日本語

Orca の右サイドバーに、ドット絵の水族館を出すプラグインです。魚、クラゲ、タツノオトシゴ、カニ、タコが暮らし、ときどきウミガメとシャチが横切り、宝箱が開きます。水をクリックするとエサが落ち、魚が食べに来ます。

眺めるためだけのもので、エージェントの状態は表示しません。ネット接続、ファイルの読み書き、データの保存はしません。Orca の追加権限も求めません。

入れ方: `orca plugin install splaika/orca-aquarium` を実行して承認し、右サイドバーの「Pixel Aquarium」（星のアイコン）を開きます。

## License

[MIT](LICENSE)
