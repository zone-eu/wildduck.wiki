# REST api


Well, the whole idea is, we can administrate wilduck via the REST api. 
So we are crafting http queries, and sending it via `curl`.

You can save these commands to `~/.bashrc` file (which is executed if you are comming through ssh, 
the `~/.profile` file is for interactive login).
Not as alias (because alias can not have arguments), but you can save them 
as bash *functions*, which behave exactly like *aliases* but can have arguments too.

# Saving functions to `~/.bashrc` file

Here is an example:

```
wduck-get-user() {
  echo "Geeting info about user with id: $1"
  curl -i http://localhost:8080/users/$1

}
```

### Crash curse about bash functions:

You only specify the function as `functionname() { ... }`, no need to specifying the 
arguments. You can call it either with or without arguments or with multiple arguments:

```
$ functionname
$ functionname myargument1
$ functionname myargument1 my2
```

If you save it to `~/.bashrc`, then you can call it as any `alias` defined there.

# REST api

In the below examples, we are taking or commands from [wildduck API](https://api.wildduck.email/).
Please refer to the official api for the latest version if this guide gets old or out of sync.

# Query user informations

```
  curl -i http://localhost:8080/users/$USERID
```
