# Deploy to server

## Create and config container
- Use template ubuntu 26.04.1 LTS
- Update system after install (apt-get update, apt-get upgrade)
- Copy and install root certificate:<br>
```
pct push 103 ./root_ca.crt /root/root_ca.crt
cp /root/root_ca.crt /usr/local/share/ca-certificates/step-home-ca.crt
update-ca-certificates
```
- Install nginx, git, sqlite3, curl<br>
`apt-get install nginx git sqlite3 curl`

Since you already have:

✅ Ubuntu LXC
✅ nginx
✅ git

you mainly need:

Python virtual environment
Clone the repo
Install dependencies
Configure Gunicorn
Configure Nginx reverse proxy
Create a systemd service

## Install sqlite
`apt update`<br>
`apt install sqlite3`

## Install Python requirements

- First verify Python:<br>
`python3 --version`

- Install required packages:<br>
```
apt update
apt install -y python3 python3-venv python3-pip build-essential
```

## Clone the private repository

For a private repository, SSH access is usually easiest.

- Generate a key:
`ssh-keygen -t ed25519`<br>
(ed25519 specifies the type of key)
- Display the key:
`cat ~/.ssh/id_ed25519.pub`

- Add the public key to GitHub: GitHub
→ Settings
→ SSH and GPG Keys
→ New SSH Key

- Test:<br>
`ssh -T git@github.com`<br>
(when connecting for the first time, there will be a warning and GitHub 
asks if the SSH host key is trusted. This needs to be confirmed by typing 'yes')

- Create folder and clone code from git:
```
mkdir -p /opt/retinento
cd /opt/retinento

git clone git@github.com:sw242/Retinento.git .
```

- Copy the sqlite database from dev workstation
  - Name of database: vocable_trainer.db
  - Location on dev workstation: /home/stefan/Retinento/instance/vocable_trainer.db
```
scp /home/stefan/Retinento/instance/vocable_trainer.db \
    root@retinento-test.fritz.box:/opt/retinento/instance/
```
- Check access rights. The db needs read and write access for the user root.<br>
`ls -l /opt/retinento/instance`<br>
Expected output:
```
root@retinento-test:/opt/retinento/instance# ls -lisa
total 2144
5459    4 drwxr-xr-x 2 root root    4096 Nov 26 12:18 .
  23    4 drwxr-xr-x 9 root root    4096 Nov 25 22:11 ..
2229 2136 -rw-r--r-- 1 root root 2187264 Nov 26 12:18 vocable_trainer.db
root@retinento-test:/opt/retinento/instance# 
```

- Test access to db:<br>
`sqlite3 /opt/retinento/instance/vocable_trainer.db ".tables"`<br>
In the output, the tables of the db will be shown:
```
root@retinento-test:/opt/retinento/instance# sqlite3 /opt/retinento/instance/vocable_trainer.db ".tables"
card_progress           cards                   library_sets          
card_sets               course_sets             study_runs            
card_study_preferences  courses                 users                 
root@retinento-test:/opt/retinento/instance# 
```


## Create a Python virtual environment
- Install venv
```
cd /opt/retinento

python3 -m venv venv
source venv/bin/activate
```

- Upgrade pip:<br>
`pip install --upgrade pip`

- Install project dependencies:<br>
`pip install -r requirements.txt`

## Test locally first

- Run flask inside the venv:<br>
`flask run --host=0.0.0.0`

- Open in web browser:<br>
http://192.168.10.12:5000

Verify the application works before adding nginx.

## Install Gunicorn
- In venv run:<br>
`pip install gunicorn`

- Start web app in gunicorn:<br>
`gunicorn --bind 0.0.0.0:8000 "app:create_app()"`<br>
(or whatever the correct module path is)

- Test:<br>
http://192.168.10.12:8000<br>
http://retinento-test.fritz.box:8000

## Create a systemd service for gunicorn

- Create systemd file<br>
`nano /etc/systemd/system/retinento-test.service`<br>
with content:
```
[Unit]
Description=Retinento Test Flask Application
After=network.target

[Service]
Type=simple
User=root
Group=root

WorkingDirectory=/opt/retinento

Environment="PATH=/opt/retinento/venv/bin"

ExecStart=/opt/retinento/venv/bin/gunicorn \
    --workers 4 \
    --bind 127.0.0.1:8000 \
    "app:create_app()"

Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

- Load, enable and start system.d service
```
systemctl daemon-reload
systemctl enable retinento-test
systemctl start retinento-test
```

- Check:
`systemctl status retinento-test`

- Get logs:
`journalctl -u retinento -f`

## Create certificates and copy to nginx
- On CA node
`/usr/local/bin/step ca certificate --not-after=2160h retinento.fritz.box retinento.crt retinento.key`
- Output:
```
✔ Provisioner: stefan.wehrmann72@googlemail.com (JWK) [kid: xpKsvbqbpqehyEWw1u37q6035qc0spXfsVzLzFYwadA]
Please enter the password to decrypt the provisioner key: 
✔ CA: https://ca.fritz.box
✔ Certificate: retinento.crt
✔ Private Key: retinento.key
```

## Configure nginx for https

- Preconditions
  - Certificates created: retinento-test.crt, retinento-test.key
  - Certificated copied to: /etc/nginx/certs
```
root@retinento-test:/etc/nginx/certs# ls -lisa
total 16
1273 4 drwx------ 2 root root 4096 Nov 25 21:40 .
 584 4 drwxr-xr-x 9 root root 4096 Nov 25 21:39 ..
2347 4 -rw-r--r-- 1 root root 1620 Nov 25 21:40 retinento-test.crt
2358 4 -rw-r--r-- 1 root root  227 Nov 25 21:40 retinento-test.key
root@retinento-test:/etc/nginx/certs# 
```

- Create nginx configuration file for retinento-test<br>
`nano /etc/nginx/sites-available/retinento-test`

- Content:<br>
```
server {
    listen 80;
    server_name retinento-test.fritz.box;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name retinento-test.fritz.box;

    ssl_certificate     /etc/nginx/certs/retinento-test.crt;
    ssl_certificate_key /etc/nginx/certs/retinento-test.key;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

- Enable site:<br>
`ln -s /etc/nginx/sites-available/retinento-test /etc/nginx/sites-enabled/`

- Test correctness of configuration:<br>
`nginx -t`

- Reload nginx:<br>
`systemctl reload nginx`

- Test in web browser:<br>
https://retinento-test.fritz.box

## Setup ACME certificate update (mode 'webroot')
- Test availability of ACME on CA server<br>
`curl https://ca.fritz.box/acme/acme/directory`<br>
The response will show a JSON struct.


### Install ACME script on node
- Download and install<br>
`curl https://get.acme.sh | sh -s email=stefan.wehrmann72@googlemail.com`
- Output:<br>
```
root@retinento:~# curl https://get.acme.sh | sh -s email=stefan.wehrmann72@googlemail.com
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
100   1032   0   1032   0      0   5221      0                              0
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
100 300.9k 100 300.9k   0      0  1.41M      0                              0
[Mon Nov 30 21:19:11 UTC 2026] Installing from online archive.
[Mon Nov 30 21:19:11 UTC 2026] Downloading https://github.com/acmesh-official/acme.sh/archive/master.tar.gz
[Mon Nov 30 21:19:11 UTC 2026] Extracting master.tar.gz
[Mon Nov 30 21:19:11 UTC 2026] Installing to /root/.acme.sh
[Mon Nov 30 21:19:11 UTC 2026] Installed to /root/.acme.sh/acme.sh
[Mon Nov 30 21:19:11 UTC 2026] Installing alias to '/root/.bashrc'
[Mon Nov 30 21:19:11 UTC 2026] Close and reopen your terminal to start using acme.sh
[Mon Nov 30 21:19:11 UTC 2026] Installing cron job
[Mon Nov 30 21:19:11 UTC 2026] bash has been found. Changing the shebang to use bash as preferred.
[Mon Nov 30 21:19:12 UTC 2026] OK
[Mon Nov 30 21:19:12 UTC 2026] Install success!
root@retinento:~# 
```
- Exit shell and re-enter shell
- Check version<br>
`~/.acme.sh/acme.sh --version`

### Register account on Step-CA
- On the client:
```
~/.acme.sh/acme.sh \
  --register-account \
  --server https://ca.fritz.box/acme/acme/directory \
  -m stefan.wehrmann72@googlemail.com
```
- Output:<br>
```
root@retinento:~# acme.sh \
  --register-account \
  --server https://ca.fritz.box/acme/acme/directory \
  -m stefan.wehrmann72@googlemail.com
[Mon Nov 30 21:22:33 UTC 2026] Account key creation OK.
[Mon Nov 30 21:22:33 UTC 2026] Registering account: https://ca.fritz.box/acme/acme/directory
[Mon Nov 30 21:22:33 UTC 2026] Registered
[Mon Nov 30 21:22:33 UTC 2026] ACCOUNT_THUMBPRINT='v-RrXq0knQ9M1z_mRF8cvcu1ypPSAMI_G_0gwudz-Eo'
```

### Setup infrastructure on node for token
- Create path on node to store the token<br>
`mkdir -p /var/www/acme-challenge/.well-known/acme-challenge`

- Add file which is used to test the connection<br>
`echo "Hello" >/var/www/acme-challenge/.well-known/acme-challenge/test.txt` 

- Configure nginx
```
cd /etc/nginx/sites-available
nano retinento
```
- Enter nginx configuration
```
server {
    listen 80;
    server_name retinento.fritz.box;

    location /.well-known/acme-challenge/ {
        root /var/www/acme-challenge;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}
server {
    listen 443 ssl;
    server_name retinento.fritz.box;

    ssl_certificate     /etc/nginx/certs/retinento.crt;
    ssl_certificate_key /etc/nginx/certs/retinento.key;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
- Remove default nginx configuration (if still exists)<br>
`rm /etc/nginx/sites-enabled/default`

- Activate new configuration by setting a link in sites-enabled<br>
`ln -s /etc/nginx/sites-available/retinento /etc/nginx/sites-enabled/`

- Test and reload nginx<br>
`nginx -t`<br>
`systemctl reload nginx`

- Test connection from CA to node (execute command on CA)<br>
`curl -v http://retinento.fritz.box/.well-known/acme-challenge/test.txt`<br>
(this should not show an 404)

- Remove test file (on node)
`rm /var/www/acme-challenge/.well-known/acme-challenge/test.txt`


### Issue and install the certificate (incl. auto-update)
- Issue certificate
```
acme.sh --issue --webroot /var/www/acme-challenge -d retinento.fritz.box \
  --server https://ca.fritz.box/acme/acme/directory --force --debug
```
- Install certificate
```
acme.sh --install-cert -d retinento.fritz.box --ecc \
  --key-file       /etc/nginx/certs/retinento.key \
  --fullchain-file /etc/nginx/certs/retinento.crt \
  --reloadcmd      "systemctl reload nginx"
```
- Output
```
root@retinento:~# acme.sh --install-cert -d retinento.fritz.box --ecc \
  --key-file       /etc/nginx/certs/retinento.key \
  --fullchain-file /etc/nginx/certs/retinento.crt \
  --reloadcmd      "systemctl reload nginx"
[Wed Dec  2 20:07:36 UTC 2026] Installing key to: /etc/nginx/certs/retinento.key
[Wed Dec  2 20:07:36 UTC 2026] Installing full chain to: /etc/nginx/certs/retinento.crt
[Wed Dec  2 20:07:36 UTC 2026] Running reload cmd: systemctl reload nginx
[Wed Dec  2 20:07:36 UTC 2026] Reload successful
```
- Check certificate<br>
`openssl s_client -connect retinento.fritz.box:443 -servername retinento.fritz.box </dev/null 2>/dev/null | openssl x509 -noout -issuer -dates`

- Check cron tab for acme job<br>
`crontab -l`

- Show settings of acme script<br>
`acme.sh --info -d retinento-test.fritz.box --ecc`


