## dispatch queueとは
dispatch queueはタスクを非同期に実行するための仕組みで，キューにタスクを追加していく形で使う。Swiftの場合、タスクはクロージャーで記述する。キューなので、タスクの実行開始は追加された順に行われる。
## dispatch queueの種類
#### 直列キュー
タスクを1つずつ実行するので、各タスクの終了は追加した順になる。キューは自分で生成する。
```
// 直列キューの生成
let queue = DispatchQueue(label: "label")
```
#### 並列キュー
タスクの終了を待たずに、次のタスクを並列に実行する。タスクの終了順は非同期の場合保証されない。アプリケーションで用意されているglobal dispatch queueの他に、自分で生成することもできる。
```
// global queueの取得
let queue = DispatchQueue.global(qos: .userInitiated)
// 並列キューの生成
let queue2 = DispatchQueue(label: "label", attributes: .concurrent)
```
#### main dispatch queue
直列キュー。メインスレッドでタスクを実行する。UIの処理はここで行う必要がある。
```
// main queueの取得
let queue = DispatchQueue.main
```
## QoS(Quality of Service)
global queueには4種類の優先度の異なるキューが存在する。優先度は`DispatchQoS.QoSClass`で列挙されている。
#### userInteractive
アニメーションをする処理など、即座に反応する必要のあるタスクを追加する。
#### userInitiated
マウスクリック時の処理など、場合によっては数秒かかっても良いタスクを追加する。
#### utility
データのダウンロードなど、すぐに結果を必要としないタスクを追加する。
#### background
バックアップなど、バックグラウンドで動作するタスクを追加する。
## dispatch queueへの追加
Swiftではタスクは`() -> Void`のクロージャーとして記述する。
#### 同期
`sync`メソッドを使う。実行中のタスクが終了するまで次の行に進まない。
```
DispatchQueue(label: "label").sync {
    print("Hello.")
}
```
#### 非同期
`async`メソッドを使う。実行中のタスクが終了のを待たずに次の行に進む。
```
DispatchQueue.global(qos: .userInitiated).async {
    print("Hello.")
}
```
## 例
時間のかかる処理の途中でUIに変更を加えたい時の例を示す。
```
DispatchQueue.global(qos: .userInitiated).async {
    // ここに非UIの時間のかかる処理が入る。メインスレッドとは違うスレッドで実行される。
    DispatchQueue.main.async {
        // UIの処理はメインスレッドで行う必要があるので、ここに記述する。
        // 時間のかかる処理はここに書いてはいけない。
    }
}
```
