

|URI|Action|ページ概要|
|---|------|---------|
| / | Get | ホーム+一覧 |
| /detail/{id} | Get | 詳細ページ |
| /login | Get | ログイン |
| /register | Get | 新規登録 |
| ? | Get | ユーザーページ |
| /articles/ | Get | 記事一覧取得 |
| /articles/create | Get | 記事作成ページ |
| /articles | Post | 記事作成 |
| /articles/{id} | Get | 記事取得 |
| /articles/{id}/edit | Get | 記事編集ページ |
| /articles/{id} | Put/Patch | 記事更新 |
| /articles/{id} | Delete | 記事削除 |

コメントとか他のCRUDもある。
LaravelのResourceを使って実装。