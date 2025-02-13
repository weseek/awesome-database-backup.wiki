## ケース: PATCH バージョンの更新

### 1. 今回の PATCH バージョンの公開

1. すでに作成されている "Release v${next patch version}" というタイトルの PR をマージする
    * ex. https://github.com/weseek/awesome-database-backup/pull/17
2. draft で作成されている Release を公開する
    1. https://github.com/weseek/awesome-database-backup/releases で Release 確認する
    1. Release を編集し、以下を設定する
        * Target: `stable`
    1. `Publish Release` を押す

### 2. 次の PATCH バージョンの準備

1. "Bump up patch version" というタイトルの PR が作成されていることを確認する (以下、 NextPatchVersion と呼ぶ)
    * https://github.com/weseek/awesome-database-backup/pulls?q=is%3Apr+is%3Aopen+%22Bump+up+patch+version%22 から確認する
2. NextPatchVersion をマージする
3. "Release ${next patch version}" というタイトルの PR が作成されていることを確認する

## ケース: MINOR/MAJOR バージョンの更新

### 1. 今回の MINOR/MAJOR バージョンの公開

1. "Release v${next patch version}" というタイトルの PR を "Release v${next minor/major version}" に変更 (以下、 ReleasePR と呼ぶ)
2. モノレポ内のすべての "pacakge.json" のバージョンを更新する
3. ReleasePR をマージする
4. draft で作成されている Release を公開する
    1. https://github.com/weseek/awesome-database-backup/releases で Release 確認する
    1. Release を編集し、以下を設定する
        * Target: `stable`
    1. `Publish Release` を押す

### 2. 次の PATCH バージョンの準備

1. "Bump up patch version" というタイトルの PR が作成されていることを確認する (以下、 NextPatchVersion と呼ぶ)
    * https://github.com/weseek/awesome-database-backup/pulls?q=is%3Apr+is%3Aopen+%22Bump+up+patch+version%22 から確認する
2. NextPatchVersion をマージする
3. "Release ${next patch version}" というタイトルの PR が作成されていることを確認する
