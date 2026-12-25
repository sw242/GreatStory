# Kapitel 2
## General

- Show infos about the host
`hostnamectl`

## ssh
### ssh agent
- Start ssh agent
```
eval "$(ssh-agent -s)"
```
Das ist eine Befehlsersetzung `$(...)`, deren Ausgabe `eval` anschließend ausführt.

Der Grund: `ssh-agent` startet im Hintergrund und muss deiner Shell mitteilen, wie man ihn erreicht. Ein gestartetes Programm kann aber keine Variablen in der Shell setzen, die es aufgerufen hat. Deshalb gibt ssh-agent die nötigen Befehle nur aus.

Das siehst du, wenn du ssh-agent -s ohne alles aufrufst:

```sh
SSH_AUTH_SOCK=/tmp/ssh-XXXXab12/agent.1234; export SSH_AUTH_SOCK;
SSH_AGENT_PID=1235; export SSH_AGENT_PID;
echo Agent pid 1235;
```
`$(ssh-agent -s)` fängt diesen Text ein. `-s` verlangt die Syntax für Bash und sh.
eval führt den Text in der aktuellen Shell aus, sodass die Variablen dort gesetzt werden.
Die Anführungszeichen sorgen dafür, dass der Text unverändert bei eval ankommt.

- Add key to ssh agent
```sh
ssh-add -t 1h ~/.ssh/retinento_test
```
`-t 1h` behält ihn nur eine Stunde im Speicher.