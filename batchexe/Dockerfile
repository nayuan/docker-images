# 使用 Eclipse Temurin 官方 JDK 26 镜像作为基础
FROM eclipse-temurin:26-jdk

# 设置环境变量
ENV NVM_DIR=/root/.nvm
ENV NODE_VERSION=20

# 安装 nvm 所需的依赖工具
RUN apt-get update && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*

# 安装 nvm
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash

# 安装指定版本的 Node.js
RUN bash -c "source $NVM_DIR/nvm.sh && nvm install $NODE_VERSION && nvm alias default $NODE_VERSION"

# 将 nvm 和 Node.js 添加到 PATH
ENV PATH="${NVM_DIR}/versions/node/v${NODE_VERSION}/bin:${PATH}"

# 验证安装
RUN java -version && \
    node --version && \
    npm --version

# 默认命令
CMD ["/bin/bash"]
