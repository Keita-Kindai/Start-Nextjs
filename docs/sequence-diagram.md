# Acme Dashboard シーケンス図

このドキュメントは、現在の実装を基にしたシーケンス図です。Next.js App Router では、ブラウザからのリクエストを Next.js サーバーが受け、Server Component がデータ取得を行って HTML / React Server Component の結果を返します。

## 1. ダッシュボード表示 (`/dashboard`)

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant Browser as ブラウザ
    participant Next as Next.js サーバー<br/>App Router
    participant Page as Dashboard Page<br/>(Server Component)
    participant Card as fetchCardData
    participant Revenue as RevenueChart
    participant Latest as LatestInvoices
    participant DB as PostgreSQL

    User->>Browser: /dashboard を開く
    Browser->>Next: GET /dashboard
    Next->>Page: page.tsx をレンダリング

    Page->>Card: 集計値を取得
    par 請求書数
        Card->>DB: SELECT COUNT(*) FROM invoices
    and 顧客数
        Card->>DB: SELECT COUNT(*) FROM customers
    and 支払状況別の金額
        Card->>DB: paid / pending を集計
    end
    DB-->>Card: 集計結果
    Card-->>Page: カード4枚分の値

    Note over Page,Latest: Suspense 境界内は個別に取得・描画される
    par 売上チャート
        Page->>Revenue: RevenueChart をレンダリング
        Revenue->>DB: SELECT * FROM revenue
        DB-->>Revenue: 直近12か月の売上
        Revenue-->>Page: チャートUI
    and 最新請求書
        Page->>Latest: LatestInvoices をレンダリング
        Latest->>DB: invoices と customers を JOIN<br/>日付順で5件取得
        DB-->>Latest: 最新の請求書
        Latest-->>Page: 請求書一覧UI
    end

    Page-->>Next: レンダリング結果
    Next-->>Browser: HTML / RSCレスポンス
    Browser-->>User: ダッシュボードを表示
```

関連する主なファイル:

- `app/dashboard/(overview)/page.tsx`
- `app/ui/dashboard/revenue-chart.tsx`
- `app/ui/dashboard/latest-invoices.tsx`
- `app/lib/data.ts`

## 2. 請求書一覧・検索 (`/dashboard/invoices`)

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant Browser as ブラウザ
    participant Search as Search<br/>(Client Component)
    participant Router as Next.js Router
    participant Page as Invoices Page<br/>(Server Component)
    participant Table as InvoicesTable
    participant Data as data.ts
    participant DB as PostgreSQL

    User->>Browser: 請求書一覧を開く
    Browser->>Router: GET /dashboard/invoices
    Router->>Page: searchParams を渡してレンダリング
    Page->>Data: fetchInvoicesPages("")
    Data->>DB: 検索条件に一致する件数を取得
    DB-->>Data: 件数
    Data-->>Page: 総ページ数
    Page->>Table: query="", currentPage=1
    Table->>Data: fetchFilteredInvoices("", 1)
    Data->>DB: invoices と customers を JOIN<br/>LIMIT 6 / OFFSET 0
    DB-->>Data: 請求書6件
    Data-->>Table: 一覧データ
    Page-->>Browser: 一覧・検索欄・ページネーション

    User->>Search: 検索語を入力
    Note over Search: 入力停止から300ms待つ<br/>(debounce)
    Search->>Router: replace(?query=検索語&page=1)
    Router->>Page: 新しい searchParams で再レンダリング

    par ページ数の再計算
        Page->>Data: fetchInvoicesPages(query)
        Data->>DB: ILIKEで一致件数を検索
        DB-->>Data: 件数
        Data-->>Page: 総ページ数
    and 一覧の再取得
        Page->>Table: query, currentPage=1
        Table->>Data: fetchFilteredInvoices(query, 1)
        Data->>DB: ILIKEで検索 + LIMIT / OFFSET
        DB-->>Data: 検索結果
        Data-->>Table: 一覧データ
    end

    Page-->>Browser: 更新されたRSCレスポンス
    Browser-->>User: 検索結果を表示

    opt ページ番号を選ぶ
        User->>Router: ?query=検索語&page=N へ移動
        Router->>Page: currentPage=N で再レンダリング
        Page->>Table: query, currentPage=N
        Table->>Data: fetchFilteredInvoices(query, N)
        Data->>DB: LIMIT 6 / OFFSET (N-1)*6
        DB-->>Data: Nページ目の結果
        Data-->>Table: 一覧データ
        Page-->>Browser: 更新された一覧
    end
```

関連する主なファイル:

- `app/dashboard/invoices/page.tsx`
- `app/ui/search.tsx`
- `app/ui/invoices/table.tsx`
- `app/ui/invoices/pagination.tsx`
- `app/lib/data.ts`

## 3. 開発用DB初期化 (`/seed`)

```mermaid
sequenceDiagram
    autonumber
    actor Developer as 開発者
    participant Browser as ブラウザ
    participant Route as GET /seed<br/>Route Handler
    participant DB as PostgreSQL

    Developer->>Browser: /seed を開く
    Browser->>Route: GET /seed
    Route->>DB: トランザクション開始
    par users
        Route->>DB: テーブル作成・初期データ追加
    and customers
        Route->>DB: テーブル作成・初期データ追加
    and invoices
        Route->>DB: テーブル作成・初期データ追加
    and revenue
        Route->>DB: テーブル作成・初期データ追加
    end
    DB-->>Route: 実行結果
    Route-->>Browser: JSONレスポンス
    Browser-->>Developer: 成功またはエラーを表示
```

> `/seed` はデータを書き込む開発用エンドポイントです。意図せず再実行しないよう注意してください。

## 現在まだつながっていない導線

以下はコンポーネントやリンクの一部は存在しますが、現在のファイル構成では処理が完成していません。

- トップページの `/login`（対応する `app/login/page.tsx` がない）
- 請求書の作成 `/dashboard/invoices/create`
- 請求書の編集 `/dashboard/invoices/[id]/edit`
- 請求書の削除処理
- 認証・認可によるダッシュボード保護

チュートリアルを進めてこれらを実装した時点で、ログインとCRUDのシーケンスを追記できます。

## シーケンス図の確認方法

### GitHub または対応Markdownプレビュー

このファイルを GitHub で開くと、Mermaid対応環境では図として表示されます。VS CodeでもMermaid対応のMarkdownプレビューを使い、このファイルを開いて `Ctrl+Shift+V`（macOSは `Cmd+Shift+V`）で確認できます。

### Mermaid Live Editor

1. <https://mermaid.live/> を開く。
2. 確認したい `mermaid` コードブロックの中身だけをコピーする。
3. 左側のエディタへ貼り付け、右側のプレビューを確認する。

### 実際の通信と照合する

1. `pnpm dev` で開発サーバーを起動する。
2. ブラウザで `http://localhost:3000/dashboard` または `http://localhost:3000/dashboard/invoices` を開く。
3. ブラウザの開発者ツールで **Network** タブを開く。
4. 検索語やページを変更し、URLの `query` / `page` とRSCリクエストを確認する。
5. サーバー側のSQL処理は `app/lib/data.ts` と、開発サーバーを起動したターミナルのログを照合する。

Server Component 内部から PostgreSQL への問い合わせはブラウザから直接行われないため、NetworkタブにはSQLそのものは表示されません。ブラウザから見えるのは Next.js サーバーへのリクエストまでです。
