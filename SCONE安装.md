此文档针对Ubuntu 18.04 版本, 参考官方文档[installation](https://sconedocs.github.io/installation/)

### 前期准备

1. 安装相关依赖
```
curl -fssl https://raw.githubusercontent.com/scontain/install_dependencies/master/install-host-prerequisites.sh | bash
```

2. 安装docker

- 官方安装指南：[https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

- 简易版脚本安装：
```
curl -fssl https://raw.githubusercontent.com/SconeDocs/SH/master/install_docker.sh | bash
```

3. 安装 Intel SGX driver

- 3.1 下载脚本
```
curl -fssl https://raw.githubusercontent.com/scontain/SH/master/install_sgx_driver.sh --output install_sgx_driver.sh

chmod u+x install_sgx_driver.sh

./install_sgx_driver.sh -h
```
- 3.2 执行脚本
```
./install_sgx_driver.sh install --auto --dkms -p metrics -p page0 -p version
```

- 3.3 查看SGX
```
./install_sgx_driver.sh check
```
如果遇到问题，强制执行
```
./install_sgx_driver.sh install --force --dkms -p metrics -p page0 -p version
```

4. 配置SGX DEVICE

- 4.1 新建dsd.sh文件
```bash
function determine_sgx_device {
    export SGXDEVICE="/dev/sgx"
    export MOUNT_SGXDEVICE="-v /dev/sgx/:/dev/sgx"
    if [[ ! -e "$SGXDEVICE" ]] ; then
        export SGXDEVICE="/dev/isgx"
        export MOUNT_SGXDEVICE="--device=/dev/isgx"
        if [[ ! -c "$SGXDEVICE" ]] ; then
            echo "Warning: No SGX device found! Will run in SIM mode." > /dev/stderr
            export MOUNT_SGXDEVICE=""
            export SGXDEVICE=""
        fi
    fi
}
```

- 4.2 查看SGXDEVICE
```sh
source dsh.sh

determine_sgx_device

echo $SGXDEVICE
```

### 5. 拉取镜像
```sh
docker pull sconecuratedimages/checksgx:latest

docker pull sconecuratedimages/crosscompilers:ubuntu18.04
```
> 可以[BaiduYun](https://pan.baidu.com/s/1z4Iq1TfsEQ5kJIU_-R6TXA)下载镜像，`docker load -i scone-images`导入镜像

### 6. Container内检查SGX device
```bash
# alternative: use --device option without --privileged flag
docker run $MOUNT_SGXDEVICE --rm sconecuratedimages/checksgx || echo "failed to open  SGX device $SGXDEVICE inside of container"
```