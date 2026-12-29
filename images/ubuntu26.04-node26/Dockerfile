# Imagem base: Ubuntu 26.04 LTS + Node.js 26
#
# Gera duas imagens a partir deste arquivo:
#   build    -> compiladores, git, python3 e npm. Use só para compilar.
#   runtime  -> só o Node, sem root. Use em produção.
#
#   docker build --target build   -t base:build .
#   docker build --target runtime -t base:runtime .
#
# Para trocar a versão do Node sem editar o arquivo:
#   docker build --target runtime --build-arg NODE_MAJOR=24 .

ARG UBUNTU_VERSION=26.04
ARG NODE_MAJOR=26

# ------------------------------------------------------------- Imagem de build
FROM ubuntu:${UBUNTU_VERSION} AS build

ARG NODE_MAJOR
ARG DEBIAN_FRONTEND=noninteractive

LABEL org.opencontainers.image.description="Base de build: Ubuntu + Node.js ${NODE_MAJOR}"

RUN apt-get update && \
    apt-get -y upgrade && \
    apt-get -y install --no-install-recommends \
      curl gnupg ca-certificates build-essential git openssh-client python3 locales && \
    curl -fsSL -o /tmp/nodesource.sh "https://deb.nodesource.com/setup_${NODE_MAJOR}.x" && \
    bash /tmp/nodesource.sh && \
    rm /tmp/nodesource.sh && \
    apt-get -y install --no-install-recommends nodejs && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Configura locale
RUN sed -i '/en_US.UTF-8/s/^# //g' /etc/locale.gen && \
    locale-gen && \
    update-locale LANG=en_US.UTF-8

ENV LANG=en_US.UTF-8 \
    LANGUAGE=en_US:en \
    LC_ALL=en_US.UTF-8

WORKDIR /base

# Falha o build se a versão instalada não for a esperada
RUN node -v && npm -v && \
    node -e "process.exit(process.versions.node.split('.')[0] === '${NODE_MAJOR}' ? 0 : 1)"

# ---------------------------------------------------------- Imagem de produção
FROM ubuntu:${UBUNTU_VERSION} AS runtime

ARG NODE_MAJOR
ARG DEBIAN_FRONTEND=noninteractive

LABEL org.opencontainers.image.description="Base de produção: Ubuntu + Node.js ${NODE_MAJOR}, sem root"

RUN apt-get update && \
    apt-get -y upgrade && \
    apt-get -y install --no-install-recommends \
      ca-certificates tini libstdc++6 libatomic1 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Só o executável do Node, sem npm nem compiladores
COPY --from=build /usr/bin/node /usr/bin/node

# Falha o build se faltar alguma biblioteca ou se crypto/Intl não funcionarem
RUN node -v && \
    node -e "require('crypto').createHash('sha256').update('x').digest('hex'); if (new Intl.NumberFormat('pt-BR').format(1234.5) !== '1.234,5') throw new Error('Intl pt-BR falhou')" && \
    groupadd -g 10001 app && \
    useradd -u 10001 -g app -m -s /usr/sbin/nologin app

ENV NODE_ENV=production \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# /app fica com o root de propósito: a aplicação lê e executa, mas não consegue
# alterar o próprio código. Se precisar gravar, crie na imagem da aplicação uma
# pasta só para isso e dê a ela o dono 10001.
WORKDIR /app
USER 10001:10001
ENTRYPOINT ["/usr/bin/tini", "--"]
