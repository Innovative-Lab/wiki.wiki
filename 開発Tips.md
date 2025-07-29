# 開発Tips
勤怠管理システム（管理画面）を例に開発Tipsをまとめます。

## 1.構成図
```
※省略あり
└── attend-pro-admin/
    ├── prisma/
    │   ├── migrations/
    │   │   └── hogehoge/
    │   │       └── migration.sql
    │   ├── schema.prisma
    │   └── seed.ts
    └── src/
        ├── app/
        │   ├── _components/
        │   └── employees/
        │       ├── [id]/
        │       │   ├── edit/
        │       │   │   └── page.tsx
        │       │   └── page.tsx
        │       ├── new/
        │       │   └── page.tsx
        │       └── page.tsx
        └── server/
            └── api/
                ├── routers/
                │   └── employees.ts
                └── root.ts
```
| ディレクトリ/ファイル                 | 説明                                                                                 |
|---------------------------------------|--------------------------------------------------------------------------------------|
| **prisma/**                           |                                                                                      |
| ├─ migration/                         | マイグレーションファイルが格納されるディレクトリ。自動生成されるので基本触らない。        |
| ├─ schema.prisma                      | DBスキーマの設定ファイル。テーブル追加や更新時に要修正。                              |
| └─ seed.ts                            | 初期データ設定ファイル。                                                             |
| **src/**                              |                                                                                      |
| ├─ app/                               |                                                                                      |
| │  ├─ _components/                    | 共通コンポーネント格納ディレクトリ                                                   |
| │  └─ employees/                      | 社員管理ディレクトリ                                                                 |
| │     ├─ [id]/page.tsx                | 閲覧画面                                                                             |
| │     ├─ [id]/edit/page.tsx           | 編集画面                                                                             |
| │     ├─ new/page.tsx                 | 新規登録画面                                                                         |
| │     └─ page.tsx                     | 一覧画面                                                                             |
| └─ server/                            |                                                                                      |
|    └─ api/                            |                                                                                      |
|       ├─ routers/                     |                                                                                      |
|       │  └─ employees.ts              | 社員管理ルーター。画面とDBとの中間地点。CRUDの処理が記載されている。                 |
|       └─ root.ts                      | メインルーター。ルーター追加したらこちらにも記載が必要。 
## 2.DBの接続設定
1. 画像貼り付ける(あとでやる)

## 3.テーブルとSEEDの作り方
1. `prisma/schema.prisma` に追加したいテーブル定義を設定
    1. 参考：[役職マスタテーブル追加PR](https://github.com/Innovative-Lab/attend-pro-admin/pull/61)
2. `bun db:push` を実行し、schemaに問題がないか確認
3. `bun db:generate --name 対応内容` を実行し、マイグレーションファイルを作成
    1. 前述PRの [migration.sql](https://github.com/Innovative-Lab/attend-pro-admin/pull/61/files#diff-c6842e186d6b31df54ab4c9dc7ea7f2f0c4b1424fa71321a630bfd2725816ef9) に該当します。(コマンド実行にて自動生成)
4. `bun db:migrate` を実行し、マイグレーションファイルを反映
5. 自身で用意したDBツールにて追加したテーブルが作成されていることを確認
