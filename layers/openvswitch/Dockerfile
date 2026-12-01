ARG BASE=quay.io/almalinuxorg/almalinux-bootc:9

FROM $BASE
RUN \
  if grep -qs 'Red Hat' /etc/redhat-release; then \
    subscription-manager repos --enable=fast-datapath-for-rhel-9-x86_64-rpms; \
  else \
    dnf install -y centos-release-nfv-openvswitch; \
  fi && \
  dnf install -y NetworkManager-ovs openvswitch3.4 && \
  systemctl enable openvswitch

COPY setup-openvswitch.sh /usr/sbin/setup-openvswitch.sh
