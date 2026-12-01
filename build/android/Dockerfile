# syntax = docker/dockerfile:experimental
# Ubuntu Noble with CA certificates available before the first apt download.
FROM buildpack-deps:noble-curl AS builder

ARG PACKAGE_NAME=android
ARG COMMIT_HASH=""

ENV PACKAGE_DIR "/root/_package/$PACKAGE_NAME"

COPY run.py /root/
COPY VERSION /root/
COPY .gclient /root/
COPY patches/ /root/patches/
COPY scripts/ /root/scripts/
COPY $PACKAGE_NAME/ /root/$PACKAGE_NAME/
RUN sed -i -E 's#http://(archive|security)\.ubuntu\.com/ubuntu#https://azure.archive.ubuntu.com/ubuntu#g' /etc/apt/sources.list.d/ubuntu.sources \
  && printf '%s\n' 'Acquire::Retries "3";' 'Acquire::https::Timeout "30";' > /etc/apt/apt.conf.d/80-build-retries \
  && /root/scripts/apt_install_x86_64.sh \
  && sudo apt-get install -y openjdk-11-jdk \
  && sudo apt-get install -y build-essential
ENV LC_ALL=C.UTF-8
RUN cd /root && python3 run.py build $PACKAGE_NAME --commit "${COMMIT_HASH}"
ENV PATH="${PATH}:/root/_source/${PACKAGE_NAME}/depot_tools"
RUN cd /root && python3 run.py package $PACKAGE_NAME
RUN mv $PACKAGE_DIR/webrtc.tar.gz /

FROM ubuntu:24.04

COPY --from=builder /webrtc.tar.gz /
