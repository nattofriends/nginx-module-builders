ARG DISTRIB
ARG RELEASE

FROM ${DISTRIB}:${RELEASE} AS stage1

ARG RELEASE

ENV DEBIAN_FRONTEND="noninteractive"
RUN apt-get update && apt-get --no-install-recommends --no-install-suggests -y install \
    git wget ca-certificates curl openssl gnupg2 apt-transport-https \
    unzip make libpcre2-dev zlib1g-dev build-essential devscripts \
    debhelper quilt lsb-release libssl-dev lintian uuid-dev \
    libhiredis-dev

FROM stage1 AS stage2

ARG NGINX_VERSION
ARG NGINX_DEB_RELEASE=1
ARG MODULE_VERSION

WORKDIR /work

COPY placeholder ./ngx_http_error_abuse_module*/ /work/ngx_http_error_abuse_module/
RUN rm ngx_http_error_abuse_module/placeholder; stat ngx_http_error_abuse_module/.git || git clone --branch ${MODULE_VERSION} https://github.com/myguard-labs/nginx-error-abuse-module ngx_http_error_abuse_module

RUN (git -C ngx_http_error_abuse_module describe --tags HEAD || echo "0+$(git -C ngx_http_error_abuse_module describe --tags HEAD --always)") | tee /tmp/module-version

RUN wget -qO - https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz | tar xzf -
WORKDIR /work/nginx-${NGINX_VERSION}

COPY debian debian

RUN dch --create --controlmaint --package libnginx-mod-http-error-abuse \
    -v $(cat /tmp/module-version)+nginx-${NGINX_VERSION}-${NGINX_DEB_RELEASE}~${RELEASE} \
    --distribution ${RELEASE} "Release (module: $(cat /tmp/module-version); for nginx ${NGINX_VERSION}-${NGINX_DEB_RELEASE})"

RUN sed -i "s/{NGINX_VERSION}/${NGINX_VERSION}-${NGINX_DEB_RELEASE}~${RELEASE}/g" debian/control

RUN dpkg-buildpackage

RUN mkdir /dist && mv ../libnginx-mod-http-error-abuse_*.deb /dist/
RUN ls /dist
