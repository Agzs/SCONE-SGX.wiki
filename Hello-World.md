
### 一、rust版Hello-world

1. 启动container 
```bash
mkdir hello_world

cd hello_world

determine_sgx_device

docker run $MOUNT_SGXDEVICE -it -v "$PWD":/src sconecuratedimages/crosscompilers:ubuntu18.04

scone rustc --version
```

2. container内，创建rust文件
```bash
cd /src

cat > main.rs << EOF
fn main() {
println!("Hello, world!");
}
EOF
```

3. container内，编译rust文件
```
scone rustc main.rs --target=x86_64-scone-linux-musl
```

4. container内，执行文件
```
SCONE_MODE=HW SCONE_VERSION=1 ./main

# 终端将会打印以下信息
export SCONE_QUEUES=4
export SCONE_SLOTS=256
export SCONE_SIGPIPE=0
export SCONE_MMAP32BIT=0
export SCONE_SSPINS=100
export SCONE_SSLEEP=4000
export SCONE_TCS=8
export SCONE_LOG=3
export SCONE_HEAP=67108864
export SCONE_STACK=2097152
export SCONE_CONFIG=/etc/sgx-musl.conf
export SCONE_ESPINS=10000
export SCONE_MODE=hw
export SCONE_ALLOW_DLOPEN=no 
export SCONE_MPROTECT=no
musl version: 1.1.24
Revision: a35a46f928fcb001bc3927e590943e05c69a736f (Thu Aug 20 15:06:56 2020 +0200)
Branch: HEAD

Enclave hash: d5854795e06d64ff951d02c5c638c1d3df9401053142ffd81a2493d5a97f9760
Hello World
```
> The output shows that SCONE is running in hardware mode `export SCONE_MODE=hw`

5. 退出容器，在Host上进行配置，官方没有给出解释。。
```
exit

cat > sgx-musl.conf << EOF
Q 1
e -1 0 0
s -1 0 0
EOF
```

6. 使用本地配置执行文件
```
SCONE_CONFIG="$PWD"/sgx-musl.conf SCONE_VERSION=1 ./main

# 终端将会打印以下信息
...
export SCONE_MODE=hw
...
Enclave hash: d5854795e06d64ff951d02c5c638c1d3df9401053142ffd81a2493d5a97f9760
Hello World
```

### 二、c版Hello-world

1. 启动container 
```bash
mkdir hello_world

cd hello_world

determine_sgx_device

docker run $MOUNT_SGXDEVICE -it -v "$PWD":/src sconecuratedimages/crosscompilers:ubuntu18.04
```

2. container内，创建C文件
```bash
cd /src

cat > helloworld.c << EOF
#include <stdio.h>
int main() {
    printf("Hello World\n");
}
EOF
```

3. container内，编译C文件
```
gcc -o helloworld helloworld.c
```

4. container内，执行文件
```
SCONE_VERSION=1 ./helloworld

# 终端将会打印以下信息
export SCONE_QUEUES=4
export SCONE_SLOTS=256
export SCONE_SIGPIPE=0
export SCONE_MMAP32BIT=0
export SCONE_SSPINS=100
export SCONE_SSLEEP=4000
export SCONE_TCS=8
export SCONE_LOG=3
export SCONE_HEAP=67108864
export SCONE_STACK=2097152
export SCONE_CONFIG=/etc/sgx-musl.conf
export SCONE_ESPINS=10000
export SCONE_MODE=hw
export SCONE_ALLOW_DLOPEN=no 
export SCONE_MPROTECT=no
musl version: 1.1.24
Revision: a35a46f928fcb001bc3927e590943e05c69a736f (Thu Aug 20 15:06:56 2020 +0200)
Branch: HEAD

Enclave hash: ba819adbc7b55716ac92cee1c3f83a42458daa3f46b7b8aab3cb483f1b011c85
Hello World
```
> The output shows that SCONE is running in hardware mode `export SCONE_MODE=hw`

5. 退出容器，在Host上进行配置
```
exit

cat > sgx-musl.conf << EOF
Q 1
e -1 0 0
s -1 0 0
EOF
```

6. 使用本地配置执行文件
```
SCONE_CONFIG="$PWD"/sgx-musl.conf SCONE_VERSION=1 ./helloworld

# 终端将会打印以下信息
...
export SCONE_MODE=hw
...
Enclave hash: ba819adbc7b55716ac92cee1c3f83a42458daa3f46b7b8aab3cb483f1b011c85
Hello World
```
