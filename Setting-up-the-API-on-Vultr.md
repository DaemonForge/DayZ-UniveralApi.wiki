If you are going to use Vultr like use this link to get 100$ in credits for your first month, it also gives me 25$ in credits at the same time 👍 
[Referal Link For Vultr](https://www.vultr.com/?ref=8465298-6G)
1. Buying a server from Vultr
2. Setting up a Linux Server
3. Securing the Linux Server
4. 


## Setting up a Linux server
if you already know how to set up a Linux server just skip down to Installing MongoDB
`nano /etc/ssh/sshd_conf`

edit `PermitRootLogin` to be `no`
```
PermitRootLogin no 
```
Allow `PasswordAuthentication`
```
(add / Uncomment)
PasswordAuthentication yes
```
run `service shhd restart`

run `adduser dayz`
and enter a secure password
run `adduser dayz sudo`

Connect to the server via putty [Putty Download](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

Next Run all updates
`sudo apt update && sudo apt upgrade -y`

## Securing your Linux Box
`sudo apt install ufw`

`sudo ufw allow ssh`

`sudo ufw enable`
enter y for yes

### Installing Fail2Ban (this is optional but recommended for larger communities that might see people trying to hack into their API
If someone is trying to hack into it should block there IP for about 10 minutes, you can edit this in the config
`sudo apt install fail2ban`
`sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`
`sudo service fail2ban restart`

## Installing the Database (mongodb)
1. Install `sudo apt-get install gnupg`
2. `sudo wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`
3. `sudo echo "deb http://repo.mongodb.org/apt/debian buster/mongodb-org/4.4 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`
4. `sudo apt-get update`
5. `sudo apt-get install -y mongodb-org`
6. `sudo systemctl start mongod`
7. `sudo systemctl daemon-reload`
8. `sudo systemctl enable mongod`
9. `sudo systemctl status mongod`

## Installing the API Service


