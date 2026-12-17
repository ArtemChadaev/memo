# Памятка
## Linux Чистый базовая настройка
### debian 13
0. Удаление прошлых упоминаний
   - ssh-keygen -R IP
1. Вход на сервер, создание пользователя
   - ssh root@IP
   - adduser user
3. Создание ssh, стандартного пользователя:
   - ssh-keygen -t ed25519 - Создание ключа
   - ssh-copy-id user@IP - Кинуть ключ на сервер
4. Основные действия, скачивания:
```bash
# Обновить всё
apt-get update
apt-get upgrade

# Стандарт что скачиваю
apt install sudo ufw 
```
Docker добавить репо
```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```
Скачать сам докер
```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Добавить лимит для логов
```bash
cat << 'EOF' | sudo tee /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF
sudo systemctl restart docker
```
Добавление прав user
```bash
usermod -aG sudo,docker user
```
5. Убрать вход по паролю:
```bash
cat << 'EOF' > /etc/ssh/sshd_config.d/00-no-password.conf
PasswordAuthentication no
KbdInteractiveAuthentication no
EOF
```
При необходимости запретить вход по root
```bash
cat << 'EOF' > /etc/ssh/sshd_config.d/00-no-password.conf
PermitRootLogin no
EOF
```
Применение
```bash
systemctl reload ssh
```
6. Закрытие портов
```bash
# Блокируем все входящие подключения по умолчанию
sudo ufw default deny incoming

# Разрешаем только SSH (22 порт)
sudo ufw allow 22/tcp

# Включаем файрвол
sudo ufw enable
```
Для сайта
```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 443/udp  # для HTTP/3 (QUIC)
```
7. Добавление swap при необходимости
```bash
# 1. Создаём файл нужного размера (2G, 4G и т.д.)
sudo fallocate -l 2G /swapfile

# 2. Ограничиваем права (обязательно, иначе система откажется его подключать)
sudo chmod 600 /swapfile

# 3. Размечаем как swap и сразу включаем
sudo mkswap /swapfile
sudo swapon /swapfile

# 4. Добавляем в автозагрузку (чтобы не слетел после перезагрузки)
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 5. Проверяем, что всё подключилось
free -h
```
