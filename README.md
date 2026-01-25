# 在 Ubuntu 虚拟机 上依托 Docker Compose 创建多用户 Wireguard VPN
- [安装 Docker 初学者教程](https://www.youtube.com/watch?v=0Z5N-iZ_JkU)
- [使用 Docker 中的 Wireguard 轻松且免费地自行托管您自己的 VPN](https://www.youtube.com/watch?v=RktXcwwaYr0&t=108s)
- [在 GitHub 上的 Wireguard 容器 Docker](https://github.com/linuxserver/docker-wireguard)
- [码头工人中心 linuxserver/wireguard](https://hub.docker.com/r/linuxserver/wireguard)
- [在 Ubuntu 上安装 Docker 引擎](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

## 准备
### 以下  2、3、4  条为可选项：
- 1.操作系统要求

   - 要安装 Docker Engine，您需要 Ubuntu 的 64 位版本

- 2.为虚拟机实例外部 IPv4 启用公共 DNS PTR 记录（以 GCP 虚拟机为例） ：左侧【网络】，【网络接口】下拉，【外部 IPv4 地址】【临时】下拉，【预留静态外部 IP 地址】，在【名称】为预留静态外部 IP 地址命名，【预留】，复制外部 IPv4 地址，到 Cloudflare 解析（即2、3、步骤），在【公共 DNS PTR 记录】下勾选【IPv4 启用】，在【PTR 域名】粘贴域名。稍候即生效

- 3.一个托管到 Cloudflare 的域名
- 4.在 Cloudflare 将域名指向虚拟机实例外部 IP：已托管的域名，【DNS】，【记录】,【添加记录】，【类型】选择 A，在【名称（必需）】下输入@，在【IPv4 地址（必需）】下输入虚拟机外部 IP 地址，关闭橙色【代理状态】，【保存】，【完成】。虚拟机实例创建完成后稍候即生效

<img width="1857" height="702" alt="11" src="https://github.com/user-attachments/assets/f227400e-3d6b-4d01-8eec-5dba2fc2baeb" />

<img width="1432" height="785" alt="12" src="https://github.com/user-attachments/assets/9470736f-89e8-4bd9-bd21-0d8c21a2660b" />


- 5.获取 root 权限:
```
sudo -i
```

- 6.您的 Linux 发行商如果提供了非官方的 Docker 软件包，在安装 Docker Engine 之前，您需要先卸载这些软件包，因为这些软件包可能会与 Docker 提供的官方软件包冲突。您必须在安装  Docker Engine  正式版之前卸载这些软件包。
此外，Docker Engine 依赖于 containerd 和 runc。Docker Engine 将这些依赖项捆绑为一个包：containerd.io。如果您之前安装了 containerd 或 runc，请卸载它们以避免与 Docker Engine 捆绑的版本冲突。
   - #### 因为 GCP 的 Ubuntu 没有预装 Docker，如果你的虚拟机是 GCP 的 Ubuntu 此步可以省略

- 运行以下命令来卸载所有冲突的包：
```
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
```
或者：
```
apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc | cut -f1)
```


- 系统升级是必须的：
```
apt update && apt upgrade -y
```

- 重新启动使更新生效：
```
reboot
```

## 在 Ubuntu 上安装 Docker Engine
### 设置 Docker apt 仓库
我们使用官方推荐的方法：

- #### 1、设置 Docker 的软件包存储库 apt
- 在新的主机上首次安装 Docker Engine 之前，您需要设置 Docker apt  存储库。之后，您可以从存储库安装和更新 Docker。

```
# 添加 Docker 官方 GPG 密钥：
apt update
apt install ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

# 将软件源添加到 Apt 源：
tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
```


- #### 2、要安装最新版本 Docker，请运行：
```
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

   - 安装完成后，Docker 服务会自动启动。要验证 Docker 是否正在运行，请使用：
```
systemctl status docker
```
   - 某些系统可能已禁用此功能，需要手动启动：
```
systemctl start docker
```

- 通过运行镜像来验证安装是否成功：
```
docker run hello-world
```
返回类似如下：

<img width="675" height="629" alt="5" src="https://github.com/user-attachments/assets/3d2b4e4a-ee65-4718-96d7-3fa500f458f0" />

   - 檢查安裝版本：
```
docker compose version
```
返回类似如下：

<img width="487" height="24" alt="10" src="https://github.com/user-attachments/assets/53a73958-6bf6-4caa-998c-fd6ddcd09acb" />

- #### 创建 yaml 文件
   * 安装nano
```
apt-get install nano
```
   * 进入根目录：
```
cd ..
```
查看：
```
ls
```
返回如下：

<img width="497" height="63" alt="6" src="https://github.com/user-attachments/assets/cb360da5-181e-43d5-9bf5-80957b097e75" />

   * 在文件夹 opt 里创建 Wireguard 文件夹
```
mkdir /opt/wireguard
```
   * 进入 wireguard 文件夹：
```
cd /opt/wireguard
```
   * 创建 yaml 文件：
```
nano docker-compose.yml
```

   * 自定义以下命令，然后Ctrl+o 保存，Enter 确认，Ctrl+x 退出命令编辑：

说明：

- 1、SERVERURL=<🚨YOUR_SERVER_IP & DOMAIN_NAME> 行：<🚨YOUR_SERVER_IP & DOMAIN_NAME>是自己虚拟机的外部 IP 或指向虚拟机的外部 IP 的域名。
  目前还不清楚的是：
  
   - 1）在 Cloudflare 上添加 DNS A 记录时，代理状态是否应该开启还不清楚，但开启与否对速度影响不大，建议开启；
  
   - 2）在虚拟机的网络接口是否应该为 IPv4 启用公共 DNS PTR 还不清楚。开启与否对速度影响不大，建议启用。方法是在虚拟机【网络接口】的【公共 DNS PTR 记录】下加入域名，为 IPv4 启用公共 DNS PTR。
  
- 2、SERVERPORT=<🚨PORT> 行与 - <🚨PORT>:51820/udp 行：<🚨PORT>是自己的端口号，可在0 到65535间自行定义，但两处必须一致。

- 3、PEERS=<🚨n> 行，有两种设置方法：

   - 1）用逗号隔开的名称列表，名称仅限字母和数字，如：s,z,h,p；

   - 2）<🚨n>是用户数量，n个用户时，<🚨n>=n。
```
---
services:
  wireguard:
    image: lscr.io/linuxserver/wireguard:latest
    container_name: wireguard
    cap_add:
      - NET_ADMIN
      - SYS_MODULE #optional
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - SERVERURL=<🚨YOUR_SERVER_IP & DOMAIN_NAME> #optional
      - SERVERPORT=<🚨PORT> #optional
      - PEERS=<🚨n> #optional
      - PEERDNS=auto #optional
      - INTERNAL_SUBNET=10.13.13.0 #optional
      - ALLOWEDIPS=0.0.0.0/0 #optional
      - PERSISTENTKEEPALIVE_PEERS= #optional
      - LOG_CONFS=true #optional
    volumes:
      - /opt/wireguard/config:/config
      - /lib/modules:/lib/modules #optional
    ports:
      - <🚨PORT>:51820/udp
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1
    restart: unless-stopped
```

[以上命令官方推荐](https://github.com/linuxserver/docker-wireguard?tab=readme-ov-file#docker-compose-recommended-click-here-for-more-info)

- 启动服务器：
```
docker compose up -d
```
- 返回类似如下：

<img width="675" height="269" alt="7" src="https://github.com/user-attachments/assets/e5a7b842-388b-4fd0-90f4-be748e276bb9" />

- 检查是否运行
```
docker container ls
```
- 返回类似如下：

<img width="675" height="118" alt="8" src="https://github.com/user-attachments/assets/bb32a565-5bb5-4a6c-bd19-329b61eb521d" />

- ### 导出配置文件
   - 在/opt/wireguar目录下导出配置文件并复制，保存文件类型为.conf，有三种方法：

     * 1.多用户且用名称列表时，<🚨名称>=名称，如：s,z,h,p：

```
cat /opt/wireguard/config/peer_<🚨名称>/peer_<🚨名称>.conf
```

   - 2. 1 个用户或多用户且未用名称列表时，<🚨n>不大于n：
     
```
cat /opt/wireguard/config/peer<🚨n>/peer<🚨n>.conf
```
返回应该如下：

<img width="788" height="211" alt="9" src="https://github.com/user-attachments/assets/a1e9b699-88d6-44fe-bb20-ad315ad7855b" />

   * 3.查看容器的输出（含二维码）,客户端运行时不会显示二维码:
```
docker compose logs
```
