## Notes
- See docs for [wild-config](https://github.com/nodemailer/wild-config)
- All filenames end with `.toml`, not shown, for brevity

## Table

| Wildduck Setting | URL | config location(s) |
| ----------------- | -- | ----- |
| IMAP, POP3, SMTP | /help | wilduck-webmail/config/default |
| user.mobileconfig | /users/{user}/asps | wildduck/config/`[api\|pop3\|imap\|default]`<BR>wildduck/config/default |
| POP3 server | $HOST:995 | wildduck/config/pop3<BR>wildduck-webmail/config/default |
| POP3 TLS    | $HOST:995 | wildduck/config/pop3<BR>wildduck/config/default <sup>[1](#1.)</sup><br>wildduck/config/tls (via include) |
| IMAP server | $HOST:993 | wildduck/config/imap<BR>wildduck-webmail/config/default |
| IMAP TLS    | $HOST:993 | wildduck/config/imap<BR>wildduck/config/default <sup>[1](#1.)</sup><br>wildduck/config/ (via include)
| SMTP MSA    | $HOST:587 | wildduck/config/default<BR>zone-mta/config/interfaces/feeder<BR>wildduck-webmail/config/default |
| SMTP hostname | $HOST:587 | zone-mta/config/pools<br>zone-mta/config/plugins/wildduck.toml |
| LMTP server | $HOST:24  | wildduck/config/lmtp<BR> |
| MongoDB DSN | - | wildduck/config/dbs<BR>zone-mta/config/dbs-production<br>zone-mta-admin/config/default |
| Redis DSN   | - | wildduck/config/dbs<BR>wildduck-webmail/config/default<BR>zone-mta/config/dbs-production<br>zone-mta-admin/config/default |
| SRS         | - | zone-mta/config/plugins/wildduck.toml<BR>haraka/config/wilduck.yaml |


<a name="1">1.</a> inheriting from default.toml didn't work for me in 2024-03. Ref [#660](https://github.com/nodemailer/wildduck/pull/660)