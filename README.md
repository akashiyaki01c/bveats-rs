# bveats-rs

[![Crates.io](https://img.shields.io/crates/v/bveats-rs)](https://crates.io/crates/bveats-rs)
[![Downloads](https://img.shields.io/crates/d/bveats-rs)](https://crates.io/crates/bveats-rs)
[![Documentation](https://docs.rs/bveats-rs/badge.svg)](https://docs.rs/bveats-rs)
[![License](https://img.shields.io/crates/l/bveats-rs)](LICENSE)
[![Maintenance](https://img.shields.io/badge/maintenance-actively--developed-brightgreen)](https://github.com/akashiyaki01c/bveats-rs)


Bve trainsim 5 向け ATS プラグインを Rust で実装するための小さなラッパライブラリです。

BVE の ATS プラグイン API（DLL エクスポート関数）を Rust のトレイトとして扱えるようにし、`extern "system"` 関数の定義をマクロで生成します。

## 特徴

- BVE ATS プラグイン API のデータ型を `repr(C)` / `repr(i32)` で定義
- `BveAts` トレイトを実装するだけでプラグインのロジックを記述可能
- `ats_main!` マクロで必要な DLL エクスポート関数をまとめて生成
- `ats_main_empty!` マクロで何もしないプラグインの雛形を生成

## 使い方

### 1. ライブラリを cdylib として構成する

BVE から読み込まれるのは DLL なので、プラグイン側クレートは `cdylib` としてビルドします。

`Cargo.toml`:

```toml
[lib]
crate-type = ["cdylib"]

[dependencies]
bveats-rs = { git = "https://github.com/akashiyaki01c/bveats-rs.git" }
```

### 2. `BveAts` を実装する

```rust
use bveats_rs::*;

#[derive(Default)]
struct MyAts {
    // 状態をここに持つ
}

impl BveAts for MyAts {
    fn load(&mut self) {}
    fn dispose(&mut self) {}

    fn set_vehicle_spec(&mut self, _spec: AtsVehicleSpec) {}
    fn initialize(&mut self, _handle: AtsInit) {}

    fn elapse(
        &mut self,
        state: AtsVehicleState,
        _panel: &mut [i32],
        _sound: &mut [i32],
    ) -> AtsHandles {
        // 例: 速度に応じて何もしないハンドル状態を返す
        let _speed = state.speed;
        AtsHandles::default()
    }

    fn set_power(&mut self, _notch: i32) {}
    fn set_brake(&mut self, _notch: i32) {}
    fn set_reverser(&mut self, _notch: i32) {}
    fn key_down(&mut self, _key: AtsKey) {}
    fn key_up(&mut self, _key: AtsKey) {}
    fn horn_blow(&mut self, _horn_type: AtsHorn) {}
    fn door_open(&mut self) {}
    fn door_close(&mut self) {}
    fn set_signal(&mut self, _signal: i32) {}
    fn set_beacon_data(&mut self, _data: AtsBeaconData) {}
}

// DLL エクスポート関数を生成する
bveats_rs::ats_main!(MyAts);
```

### 3. Windows 向けにビルドする

```sh
cargo build --release --target i686-pc-windows-msvc
```

ターゲットは利用する BVE 環境に合わせて選択してください。生成された DLL を BVE の車両データから参照します。

## 提供している主な型

- `BveAts`: ATS プラグインの振る舞いを定義するトレイト
- `AtsVehicleSpec`: 車両諸元
- `AtsVehicleState`: 毎フレーム渡される車両状態
- `AtsBeaconData`: 地上子情報
- `AtsHandles`: BVE に返すハンドル出力
- `AtsKey`, `AtsInit`, `AtsSound`, `AtsHorn`, `AtsConstantSpeed`: API で使う列挙値
- `ATS_VERSION`: プラグインバージョン (`0x00020000`)

## 注意事項

- `ats_main!($t)` は `$t: Default` を前提に、内部で `static OnceLock<Mutex<$t>>` を生成します。
- `elapse` にはパネル配列・サウンド配列が長さ 256 のスライスとして渡されます。
- BVE の ATS プラグイン API は Windows 向けです。実行・読み込みは Windows 環境を前提としてください。
- BVE ATS プラグイン API のヘッダ仕様（著作者表示: Rock_On様, mackoy様）を参考にしています。利用・再配布時は参照元の条件も確認してください。

## ライセンス

このリポジトリは `MIT OR Apache-2.0` のデュアルライセンスです。

- `LICENSE-MIT`
- `LICENSE-APACHE`

## 参考

- [Bve trainsim 5](https://bvets.net/)
