ARG DISTRIB
ARG RELEASE

FROM ${DISTRIB}:${RELEASE} AS stage1

ARG RELEASE

ENV DEBIAN_FRONTEND="noninteractive"
RUN apt-get update && apt-get --no-install-recommends --no-install-suggests -y install \
    git wget ca-certificates curl openssl gnupg2 apt-transport-https \
    unzip make libpcre2-dev zlib1g-dev build-essential devscripts \
    debhelper quilt lsb-release libssl-dev lintian uuid-dev \
    libluajit-5.1-dev libnginx-mod-http-ndk-dev

FROM stage1 AS stage2

ARG NGINX_VERSION
ARG NGINX_DEB_RELEASE=1
ARG MODULE_VERSION
ARG NDK_VERSION

WORKDIR /work

COPY placeholder ./lua-nginx-module*/ /work/lua-nginx-module/
RUN rm lua-nginx-module/placeholder; stat lua-nginx-module/.git || git clone --branch ${MODULE_VERSION} https://github.com/openresty/lua-nginx-module lua-nginx-module
RUN git -C lua-nginx-module describe --tags HEAD | tr -d v | tee /tmp/module-version

RUN wget -qO - https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz | tar xzf -
WORKDIR /work/nginx-${NGINX_VERSION}

COPY debian debian

RUN dch --create --controlmaint --package libnginx-mod-http-lua \
    -v "1:$(cat /tmp/module-version)-nginx-${NGINX_VERSION}-${NGINX_DEB_RELEASE}~${RELEASE}" \
    --distribution ${RELEASE} "Release (module: $(cat /tmp/module-version); for nginx ${NGINX_VERSION}-${NGINX_DEB_RELEASE})"

RUN sed -i \
    -e "s/{NDK_VERSION}/${NDK_VERSION#v}/g" \
    -e "s/{NGINX_VERSION}/${NGINX_VERSION}-${NGINX_DEB_RELEASE}~${RELEASE}/g" \
    debian/control

RUN dpkg-buildpackage

RUN mkdir /dist && mv ../libnginx-mod-http-lua_*.deb /dist/
RUN ls /dist
