After we are in, we can perform the following to stablize our shell session:

If target have python:
```
python -c 'import pty;pty.spawn("/bin/bash")'
Ctrl+Z (suspend the session)
```