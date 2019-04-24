## props
- data-users: Redmine 上の対象ユーザ ID の JSON 配列
- data-url: ホスト Redmine の URL
- data-api-key: Redmine の REST API アクセスキー
- data-workload: 1 人日の稼働時間 ( 週休は 2 日固定 )

## Specifications
- Tickets
    - 期日未設定を無視
    - 予定工数 estimated_hours が NULL のとき、チケット開始日 start_date ～ チケット期日 due_date までの日数差分 x 稼働時間 workload を予定工数とする