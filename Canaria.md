## タスク管理ツール
### 機能
- タスクの追加
  - タスクの名前を自由に入力可能
- タスクのステータス変更
  - 新規 / 完了の 2 種類
- タスクの削除

#### 2020/01/19 構想
- セクションがある CRUD
- タスクがある CRUD
- タスクはセクションに紐づく
- セクションに紐付いたタスクがあるとセクションを削除できない

## 使用している技術
- AngularFire
- NgRx

### 実装ポイント
#### Architecture
- Layered Architecture 採用
- NgRx の store に ducks パターンを採用

#### Angular App としてのルール
- Presentational component の ChangeDetectionStrategy を OnPush に
- angular.json にて schematics の設定を追加

#### その他
- TSLint
- stylelint
- Prettier
- CircleCI
- TypeScript
  - `strict: true`
- 単体テスト
  - code coverage を 100% に設定
