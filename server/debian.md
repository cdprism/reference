## debian13换源
  ```
  nano /etc/apt/sources.list.d/debian.sources
  ```
  ```
  Types: deb
  URIs: https://mirrors.aliyun.com/debian
  Suites: trixie trixie-updates trixie-backports
  Components: main contrib non-free non-free-firmware
  Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
  
  Types: deb
  URIs: https://mirrors.aliyun.com/debian-security
  Suites: trixie-security
  Components: main contrib non-free non-free-firmware
  Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
  ```
按 `Ctrl+O` 保存，回车，按 `Ctrl+X` 退出
运行 `sudo apt update` 使配置生效