Boolean (PG): It is possible that ssh keys for another user is hidden under the keys folder inside the user's .ssh folder that we have access to, suppose we want to connect locally with these keys:
```
ssh -o "IdentitiesOnly=yes" -i <path_to_key> <user>@ip
```

Clue (PG): By reading the virtual file /proc/self/cmdline on linux, it is possible to read how a process is started using cmdline, and valid credentials might be able to be hunted in this way

Clue (PG): By supplying the path-as-is parameter in curl, curl can be used to exploit path traversal attack, which otherwise can't as curl automatically remove ../ in attempt to normlize the request

```
curl --path-as-is http://<ip>:3000/../../../../../../../../etc/passwd
```