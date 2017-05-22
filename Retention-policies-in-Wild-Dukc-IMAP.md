All Spam and Trash folders have a maximum retention time set to 30 days, other folders do not have retention time set by default. You can set the retention time when creating users via HTTP API using the `retention` property. It is a numeric field that if set, causes all mailboxes of the user to have a retention time of the value in milliseconds. 

> Spam and Trash folders can not have longer than 30 days of retention, so if you use a larger value it is capped at 30 days

For example if you want to have a default retention policy of 90 days, then use `7776000000` as the retention value (90 * 24 * 3600 * 1000). If defined then this value also applies to any new folders the user creates.

```
curl -XPOST "http://localhost:8080/user/create" -H 'content-type: application/json' -d '{
  "username": "testuser",
  "password": "secretpass",
  "retention": 7776000000
}'
```

Retention time applies per mailbox but currently there is no means to modify mailboxes via HTTP API so if you need to, then you can change the retention time directly in the database.

```
db.mailboxes.updateOne({
  _id: ObjectId("592296ca50d6c82933e5a307")
}, {
  $set: {
    retention: 7776000000
  }
})
```

> Updating retention policy for a mailbox directly in database does not change retention time for existing messages, it only applies to new messages.
