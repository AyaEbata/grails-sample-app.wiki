初期起動時にテストデータを投入する。

```Groovy
class BootStrap {
    def init = { servletContext ->
        Environment.executeForCurrentEnvironment {
            development {
                // 初期起動時に実行させたい処理
                // （今回はテストデータの投入）
            }
        }
    }
}
```
