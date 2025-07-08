# 開発Tips
勤怠管理システム（管理画面）を例に開発Tipsをまとめます。

## 1.構成
```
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
        │   ├── api/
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