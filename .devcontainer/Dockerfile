FROM kalilinux/kali-rolling:latest

ENV DEBIAN_FRONTEND=noninteractive

# 更新並安裝完整工具組
# kali-linux-default 包含大部分 CTF 常用工具
RUN apt-get update && apt-get upgrade -y && \
    apt-get install -y kali-linux-default \
    sagemath \
    gdb-multiarch \
    python3-pwntools \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# 安裝 pwndbg
RUN git clone https://github.com/pwndbg/pwndbg /opt/pwndbg && \
    cd /opt/pwndbg && \
    ./setup.sh

# 建立一個非 root 使用者 kali
RUN useradd -m kali && echo "kali:kali" | chpasswd && adduser kali sudo
USER kali
WORKDIR /home/kali
