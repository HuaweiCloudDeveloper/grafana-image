# Memcached部署指南

## ‌一、环境准备
### 系统配置
> -  服务器：鲲鹏服务器
> -  操作系统：Huawei Cloud EulerOS 2.0 64bit 
> - CPU: 2vCPUs 或更高
> - RAM: 4GB 或更大
> - Disk: 至少 40GrB

## ‌二、安装部署部署

### 1.安装docker
参考：[安装Docker](https://support.huaweicloud.com/bestpractice-hce/hce_bp_0002.html)

### 2.拉取官方镜像
```bash
docker pull grafana/grafana:12.1.0
```

### 3.容器启动
```bash
mkdir -p /var/lib/grafana
chmod 777 /var/lib/grafana 

docker run -d \
  --name grafana \
  -p 3000:3000 \
  -v /var/lib/grafana:/var/lib/grafana \
  --restart=always \  # 容器退出时自动重启
  grafana/grafana:latest
```
