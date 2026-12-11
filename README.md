# cq-heartbeat

每小時檢查一次家裡交易筆電的心跳；超過 90 分鐘沒更新就推 LINE 通知。

- 檢查邏輯：`.github/workflows/heartbeat.yml`
- 心跳來源：交易程式每 55 分鐘寫入一個 secret gist
- 需要的 repo secrets：`HEARTBEAT_GIST_ID`、`HEARTBEAT_GH_TOKEN`（只有 gist 權限）、`LINE_CHANNEL_ACCESS_TOKEN`、`LINE_USER_ID`

本 repo 只放這個檢查，不含交易程式。
