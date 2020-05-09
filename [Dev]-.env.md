動作のためには .env ファイルの設置が必要です。
.env.sample をもとに .env を作成し、それぞれの値を適切に設定してください。

## .env.sample 
```
# working environment
environment=development
# https://api.slack.com/apps/A012EC4TAUQ/oauth の OAuth Access Token
slack_token=xxxxxxxxx
# slack channel name
slack_channel=vscovid19
```

## environment が取り得る値
- production … 本番環境用
- development … 開発作業時用
- test … CircleCI等のテスト時

開発作業時の environment の値は development に設定してください。

## slack_token
ボットが Slack に対してポストする際の認証用トークンです。必要な場合は Slack 等で開発者陣に問い合わせてください。

## slack_channel
ボットが Slack に対してポストする先のチャンネル名。
