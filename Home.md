## 学習メモ
このページに学んだことや調べたことを記載する

## 全体的な説明
- [Androidのライフサイクルの基礎からViewModel, LiveData, Kotlin Coroutinesまでを流れるように説明したい: Qiita](https://qiita.com/takahirom/items/3f012d46e15a1666fa33)

## DataBinding
`app/build.gradle` に以下の記述を追加する。
```gradle
android {

    /// ...省略...

    buildFeatures {
        dataBinding true
    }
}
```

プログラムではなく、宣言形式でUIコンポーネントをアプリのデータソースにバインドできる。

```xml
<TextView
        android:text="@{viewmodel.userName}" />
```

コードの場合は次の通り
```kotlin
    findViewById<TextView>(R.id.sample_text).apply {
        text = viewModel.userName
    }
```

- [Databinding: Android デベロッパー](https://developer.android.com/jetpack/androidx/releases/databinding?hl=ja)
- [データバインディング ライブラリ: Android デベロッパー](https://developer.android.com/topic/libraries/data-binding?hl=ja)
- [Data Binding in Android: コードラボ](https://codelabs.developers.google.com/codelabs/android-databinding/#0)

## package構成
特に定まっていない。とりあえず、以下を参考にする。
- [Androidアプリのパッケージ構成の個人的ベストプラクティス](http://kobakei.hatenadiary.jp/entry/2017/04/10/173226)

# MVVMの構成について
## Repository
- [【Android】MVVMについて: Qiita](https://qiita.com/s_emoto/items/08e46b18f72c3b303b12)を参考にした。
  - 必須ではないが、実際にデータが保存されている場所に直接アクセスするクラスを用意する。
  - 必要に応じて、CRUDを行うメソッドを実装する