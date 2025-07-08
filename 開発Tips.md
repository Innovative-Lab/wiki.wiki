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