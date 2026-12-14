ARG DISTRIB
ARG RELEASE

FROM ${DISTRIB}:${RELEASE} AS stage1

ARG RELEASE

ENV DEBIAN_FRONTEND="noninteractive"
RUN apt-get update && apt-get --no-install-recommends --no-install-suggests -y install \
    git wget ca-certificates curl openssl gnupg2 apt-transport-https \
    unzip make libpcre2-dev zlib1g-dev build-essential devscripts \
    debhelper quilt lsb-release libssl-dev lintian uuid-dev

FROM stage1 AS stage2

ARG NGINX_VERSION
ARG NGINX_DEB_RELEASE=1
ARG MODULE_VERSION

WORKDIR /work

COPY placeholder ./ngx_devel_kit*/ /work/ngx_devel_kit/
RUN rm ngx_devel_kit/placeholder; stat ngx_devel_kit/.git || git clone --branch ${MODULE_VERSION} https://github.com/vision5/ngx_devel_kit ngx_devel_kit
RUN git -C ngx_devel_kit describe --tags HEAD | tr -d v | tee /tmp/module-version

RUN wget -qO - https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz | tar xzf -
WORKDIR /work/nginx-${NGINX_VERSION}

COPY debian debian

RUN dch --create --controlmaint --package libnginx-mod-http-ndk \
    -v "1:$(cat /tmp/module-version)-nginx-${NGINX_VERSION}-${NGINX_DEB_RELEASE}~${RELEASE}" \
    --distribution ${RELEASE} "Release (module: $(cat /tmp/module-version); for nginx ${NGINX_VERSION}-${NGINX_DEB_RELEASE})"

RUN sed -i "s/{NGINX_VERSION}/${NGINX_VERSION}-${NGINX_DEB_RELEASE}~${RELEASE}/g" debian/control

RUN dpkg-buildpackage

RUN mkdir /dist && mv ../libnginx-mod-http-ndk_*.deb /dist/
RUN ls /dist
