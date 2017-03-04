```
heroku pg:backups:capture
heroku pg:backups:download
```

でカレントディレクトリに `latest.dump` が作成される。次に

```
pg_restore --verbose --clean --no-acl --no-owner -h localhost -U myuser -d mydb latest.dump
```

でrestore完了。(オプション -U や -d のパラメーターを適宜変更する必要あり)

参照 https://devcenter.heroku.com/articles/heroku-postgres-import-export