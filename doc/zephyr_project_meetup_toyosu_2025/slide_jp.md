---
marp: true
theme: default
size: 16:9
paginate: true
headingDivider: 2
header: Rust on Zephyr おためし
footer: (C) 2025 Kenta Ida
---

# Rust on Zephyr おためし

<!--
_class: lead
_paginate: false
_header: ""
-->

<style>
img[alt~="center"] {
  display: block;
  margin: 0 auto;
}
</style>

## 自己紹介

![bg right:25% width:6cm](./fuga_300px.png)

* 井田　健太
* ESP32を使ったスマートホーム機器のファームウェア開発
    * ECHONET LiteとかMatterとか
* Zephyr歴：累計1か月くらい？
    * NordicとNXPの環境をちょっと触った
* 技術書典18 (2025年春)：ZephyrでRust本を出した

## ZephyrのRustサポート

* Zephyr 4.1.0 (2025年3月8日リリース) よりサポート追加
* **zephyr-lang-rust** モジュールでRustサポートを提供
    * Zephyr 4.2.0でちょっと更新版になった

## zephr-lang-rustの内容

* **zephyr-sys**: ZephyrのC APIをRustから呼び出すための低レベル・バインディング
* **zephyr**: より高レベルで安全なRust APIを提供するラッパーライブラリ
* **zephyr-build**: ビルドプロセスを支援するユーティリティ

## 現状のRustサポート状況

### できること

* 基本的なZephyrカーネル機能（タスク管理、同期プリミティブ、タイマーなど）のRustからの利用
* printk関数によるメッセージ出力や <br/> `log` クレートによるZephyrのログシステムの利用
* GPIOの制御

## 現状のRustサポート状況

### 制限

* Zephyrのごく一部のAPIのみのバインディング実装
* 一部の高度な機能やZephyr外のMCU固有の機能には追加バインディングが必要

## 試してみた

### 対象ボード

* Seeed XIAO nRF52840 Sense
    * Nordic nRF52840 + 加速度センサ

### 開発環境

* nRF Connect SDK 3.1.0 (Nordicの公式開発環境)
    * Zephyr 4.1.0 + Nordicの修正
* Ubuntu 24.04 LTS

## Rustサポート・モジュールの有効化

* nRF Connect SDKはZephyrのモジュールをホワイトリスト方式で管理
    * マニフェストの `name-allowlist` で指定
* Rustサポートはホワイトリストに含まれていないので標準では追加不可
* -> nRF Connect SDKのマニフェストを修正

## マニフェストの修正箇所

* `~/ncs/v3.1.0/nrf/west.yml` (nrfutil sdk-managerのデフォルトディレクトリ)
* manifest/projects\[zephyr\]/import/name-allowlist のリストに `zephyr-lang-rust` を追加

<style scoped>
pre {
  font-size: 0.8em;
  line-height: 1;
}
</style>

```yaml
manifest:
...
  projects:
    - name: zephyr
      repo-path: sdk-zephyr
      revision: b1c76998edb2252cc10bb911ca7a9973972d1888
      import:
...
        name-allowlist:
          - percepio
...
          - zcbor
          - zephyr-lang-rust    // 113行目に追加
          - zscilib
```

## Rustサポートモジュールの有効化(再)

* マニフェスト修正後、Rustサポートモジュールを有効化

```bash
west config manifest.project-filter +zephyr-lang-rust
west update
```

* `zephyr-lang-rust`モジュールのダウンロード
  * `~/ncs/v3.1.0/modules/lang/rust`


# Rustからこんにちは

RustからHello World

## プロジェクトの構成

* 一般的なZephyrプロジェクト + Rustのソース

```run
├── build.rs              -- ビルドスクリプト
├── Cargo.toml            -- Rustのプロジェクト定義
├── CMakeLists.txt        -- Zephyrのプロジェクト
├── prj.conf              -- Zephyrのプロジェクト設定
├── src
│   └── lib.rs            -- Rustのソース
├── sysbuild.conf         
└── xiao_nrf52840.overlay -- XIAO nRF52840用のDevice Tree Overlay
```

## ビルドスクリプト build.rs

* zephyr-lang-rust のサンプルコードと同様
    * Device Tree定義をRust側から参照するために必要なビルド処理

```rust
fn main() {
    zephyr_build::dt_cfgs();
}
```

## Cargo.toml

* `[build-dependencies]` に `zephyr-build` を追加
* 通常の依存関係に `zephyr` を追加
* `crate-type` を `staticlib` に変更

<style scoped>
pre {
  font-size: 0.7em;
  line-height: 1;
}
</style>

```toml
[package]
name = "rustapp"
version = "0.1.0"
edition = "2021"
description = "The description of my app"
license = "Apache-2.0 or MIT"

[lib]
crate-type = ["staticlib"]

[dependencies]
zephyr = "0.1.0"
log = "0.4.22"

[build-dependencies]
zephyr-build = "0.1.0"
```

## src/lib.rs (1/3)

* blinkyサンプルを改造
* `zephyr::printk!`, `zephyr::printkln!` でメッセージ出力
* `zephyr::set_logger()` を呼び出しておくことにより、 `log` クレートを使用可能

```rust
#![no_std]
#![allow(unexpected_cfgs)]
use log::{info, warn};
use zephyr::raw::GPIO_OUTPUT_ACTIVE;
use zephyr::time::{sleep, Duration};
#[no_mangle]
extern "C" fn rust_main() {
    unsafe {
        zephyr::set_logger().unwrap();
    }
    zephyr::printkln!("[printk] Hello world from Rust on {}", zephyr::kconfig::CONFIG_BOARD);
    info!("Hello world from Rust on {}", zephyr::kconfig::CONFIG_BOARD);
    warn!("Starting blinky");
    do_blink();
}
```

## src/lib.rs (2/3)

* `zephyr::devicetree` - デバイスツリーの定義に対応したモジュールが定義
  * XIAO nRF52840のボード定義 `led0` と `led1` のLEDのエイリアス定義
    * `zephyr::devicetree::aliases::led0` で参照可能
    * `is_ready` デバイス有効か確認
    * `configure` でGPIOの初期化
    * `toggle_pin` で出力のトグル
* 各種操作には `GpioToken` 型への可変参照が必要


```rust
fn do_blink() {
    let mut led0 = zephyr::devicetree::aliases::led0::get_instance().unwrap();
    let mut led1 = zephyr::devicetree::aliases::led1::get_instance().unwrap();
    let mut gpio_token = unsafe { zephyr::device::gpio::GpioToken::get_instance().unwrap() };
```

## src/lib.rs (3/3)

* 500[ms]ごとにLEDを点灯・消灯

```rust
    if !led0.is_ready() { warn!("LED0 is not ready"); loop {} }
    if !led1.is_ready() { warn!("LED1 is not ready"); loop {} }
    unsafe {
        led0.configure(&mut gpio_token, GPIO_OUTPUT_ACTIVE);
        led1.configure(&mut gpio_token, GPIO_OUTPUT_ACTIVE);
    }
    let duration = Duration::millis_at_least(500);
    loop {
        unsafe {
            led0.toggle_pin(&mut gpio_token);
            led1.toggle_pin(&mut gpio_token);
        }
        sleep(duration);    // 500ms待ち
    }
}
```


## prj.conf

* `CONFIG_RUST` - Rustの言語サポート
* `CONFIG_RUST_ALLOC` - Rust側のグローバル・メモリ・アロケータを有効化
  * `alloc::vec::Vec` などヒープを使う機能に必要
* `CONFIG_MAIN_STACK_SIZE=4096` メインタスクのスタックサイズを4kiBに変更
  * スタックが多い目に必要

```kconfig
## Rust config
# Increase stack size for Rust main function
CONFIG_MAIN_STACK_SIZE=4096
# Enable Rust support
CONFIG_RUST=y
# Enable Rust allocator
CONFIG_RUST_ALLOC=y   
```

## CMakeLists.txt

* `rust_cargo_application()` を呼び出す

```cmake
cmake_minimum_required(VERSION 3.20.0)

find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(hello_rust)

rust_cargo_application()
```

## ビルド

* プロジェクトをビルド

```bash
cd zephyr-rust-examples/hello_rust
west build -p -b xiao_ble/nrf52840/sense -- -DCONF_FILE=prj.conf -DDTC_OVERLAY_FILE=xiao_nrf52840.overlay
cd build   # zephyr-rust-examples/hello_rust/build
west build # 2回目からは `build` ディレクトリ内で `west build` を呼び出すだけで良い
```

## 実行

```shell
$ cd build
$ probe-rs run --chip nrf52840_xxAA hello_rust/zephyr/zephyr.elf
      Erasing ✔ 100% [####################]  68.00 KiB @  45.14 KiB/s (took 2s)
  Programming ✔ 100% [####################]  68.00 KiB @  84.49 KiB/s (took 1s)
     Finished in 2.31s
 WARN probe_rs::rtt: Buffer for up channel 1 not initialized
 WARN probe_rs::rtt: Buffer for up channel 2 not initialized
 WARN probe_rs::rtt: Buffer for down channel 1 not initialized
 WARN probe_rs::rtt: Buffer for down channel 2 not initialized
04:54:39.551: [printk] Hello world from Rust on xiao_ble
04:54:43.478: *** Booting nRF Connect SDK v3.1.0-preview1-6ac17a9a45d9 ***
04:54:43.478: *** Using Zephyr OS v4.1.99-b1c76998edb2 ***
04:54:43.478: [00:00:00.311,767] <inf> rust: rustapp: Hello world from Rust on xiao_ble
04:54:43.478: [00:00:00.311,889] <wrn> rust: rustapp: Starting blinky
04:54:43.478: [00:00:00.312,011] <wrn> rust: rustapp: Inside of blinky
```

## ほかにできていること

* CFFIがあるので頑張ればZephyrの機能はすべて使える
  * 頑張れば…
* 一応動作確認したこと
  * I2C接続6軸IMUへのアクセス
  * Bluetooth機能の呼び出し
* embedded-halが実装されるといいな…
  * Device Treeと統合されると強いはず…

## まとめと感想

* Zephyr RustサポートをnRF52で試してみた
* 動かすには多少調整が必要
* Lチカ、I2C、Bluetoothくらいは頑張ればなんとか
* 公式リポジトリは7月くらいで止まってるので進むといいなぁ
* 試したコードはこちら: https://github.com/ciniml/zephyr_rust_examples