ARG BASE=quay.io/almalinuxorg/almalinux-bootc:9

FROM $BASE
ARG RHN_EXTRA_REPO=""
ARG OPENVSWITCH_VERSION=3.4

RUN \
  if [ "x$RHN_EXTRA_REPO" != "x" ]; then \
    (subscription-manager repos --enable="$RHN_EXTRA_REPO" || (subscription-manager repos --list && false)); \
  else \
    dnf install -y centos-release-nfv-openvswitch; \
  fi && \
  dnf install -y NetworkManager-ovs "openvswitch${OPENVSWITCH_VERSION}" && \
  systemctl enable openvswitch

COPY setup-openvswitch.sh /usr/sbin/setup-openvswitch.sh
