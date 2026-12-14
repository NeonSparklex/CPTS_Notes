Boolean (PG): It is possible that ssh keys for another user is hidden under the keys folder inside the user's .ssh folder that we have access to, suppose we want to connect locally with these keys:
```
ssh -o "IdentitiesOnly=yes" -i <path_to_key> <user>@ip
```