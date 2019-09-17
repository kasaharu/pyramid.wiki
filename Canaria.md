## タスク管理ツール
### 機能
- タスクの追加
  - タスクの名前を自由に入力可能
- タスクのステータス変更
  - 新規 / 完了の 2 種類
- タスクの削除

### 実装ポイント
#### Architecture
- Layered Architecture 採用
- 

#### Angular App としてのルール
- Presentational component の ChangeDetectionStrategy を OnPush に

#### 設定
- angular.json にて schematics の設定を追加
