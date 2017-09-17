> Component status: **EXPERIMENTAL**. Do not use

WildDuck has an IRC server component built in that allows for the server users to connect using IRC. Unauthenticated access is not allowed, all users need to authenticate with their account or application-specific password.

Wild Duck IRC is not a typical IRC server. It does not connect to the IRC network and only allows team access making it mostly useful as an internal group chat server.

**Note about usernames**

When logging in with an email address as username you can replace the @ symbol in the address with + symbol (`username@example.com` can also identify as `username+example.com`)

### Supported authentication schemes

All authentication schemes use USER value as the username. NICK is not used for authentication.

#### 1\. PASS + USER

If the client issues PASS command then authentication is attempted after USER command

#### 2\. SASL PLAIN

If the client supports CAP then it can use AUTHENTICATE PLAIN for logging in

#### 3\. NickServ

After issuing NICK and USER commands the client can also identify itself with the NickServ IDENTIFY command
