## Upgrade Linux Service
1. Stop Service
```bash
sudo systemctl stop DayZWebService
```
2. Enter the directory
```bash
cd /var/opt/DayZWebApi
```
3. Download file and override the existing file
```bash
sudo wget https://github.com/daemonforge/DayZ-UniveralApi/releases/download/Latest-Linux/dayzwebservice-linux -O dayzwebservice-linux
```
4. make sure it has execute permissions 
```bash
sudo chmod +x dayzwebservice-linux
```
5. Restart service
```bash
sudo systemctl start DayZWebService
```