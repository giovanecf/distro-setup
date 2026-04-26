# distro-setup
Some configurations on fresh install distro linux 


## First command junk:
```bash
cd ~/Downloads; sudo dpkg -i *.deb; sudo apt update; sudo apt install -f -y; sudo apt install supertuxkart git curl axel neofetch rsync openssh-server openssh-client vlc indicator-cpufreq python-is-python3 python3-pip -y; sudo apt upgrade -y; sudo apt autoremove -y; sudo apt update; mkdir ~/app/; cd ~/app/; git clone https://github.com/suportefafar/docker_installs.git; cd docker_installs/; chmod +x install_docker_nproxyman.sh; ./install_docker_nproxyman.sh; sudo groupadd docker; sudo usermod -aG docker $USER; newgrp docker; docker run hello-world; sudo sed -i '/^vm.swappiness=/d; $a vm.swappiness=10' /etc/sysctl.conf; sudo sysctl -p; curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash; \. "$HOME/.nvm/nvm.sh"; nvm install 22; node -v; nvm current; npm -v
```

## For monitor applets:
```bash
sudo apt install --no-install-recommends gnome-applets -y && sudo apt install xsensors smartmontools fonts-symbola -y
```

## Desactivating BD PROCHOT for solving underclocking:
```bash
sudo apt install msr-tools -y;
sudo modprobe msr;
sudo wrmsr -a 0x1FC 262144;
```

### Desactivating BD PROCHOT on boot:
```bash
sudo apt update && sudo apt install msr-tools -y;
sudo nano /usr/local/bin/disable-bd-prochot.sh
```

Paste inside the created file:
```
#!/bin/bash
# Carrega o módulo MSR
modprobe msr
# Desativa o bit do BD PROCHOT (Registro 0x1FC)
wrmsr -a 0x1FC 262144
```

Then:
```bash
sudo chmod +x /usr/local/bin/disable-bd-prochot.sh;
sudo nano /etc/systemd/system/disable-bd-prochot.service
```

Paste inside the created service file:
```
[Unit]
Description=Desativa o BD PROCHOT no Boot (Correção Clock 800MHz)
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/disable-bd-prochot.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Then active the service:
```bash
sudo systemctl daemon-reload;
sudo systemctl enable disable-bd-prochot.service;
sudo systemctl start disable-bd-prochot.service;
```

Check the status:
```bash
systemctl status disable-bd-prochot.service
```

