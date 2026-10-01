After we are in, we can perform the following to stablize our shell session:

If target have python:
```
python -c 'import pty;pty.spawn("/bin/bash")'
Ctrl+Z (suspend the session)
stty raw -echo
fg (foreground)
#Note: this only works on /bin/bash for some reason, the default shell on for the taker of this note is zsh 
```