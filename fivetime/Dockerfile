# NFS-Ganesha with TLS client identities (branch tls-identity-cqos-reclaim), on the Ceph
# image the cluster runs, for a CephNFS of its own (spec.server.image).
#
#   podman build -t <registry>/ceph-nfs-ganesha:<tag> fivetime/
#
# Everything is pinned: the base by digest, the sources by commit and the
# Ceph headers by version. Only the Ganesha packages of the base are
# replaced; every Ceph library and daemon stays as it is.

ARG CEPH_IMAGE=ghcr.io/fivetime/ceph@sha256:aac0314912929c4511a7ee88a6229a713054831b129d4492936546413f56dd35

FROM ${CEPH_IMAGE} AS build
# Must be the Ceph version of the base image (ceph --version).
ARG CEPH_DEVEL_VERSION=20.2.5
ARG GANESHA_REPO=https://github.com/fivetime/nfs-ganesha.git
ARG GANESHA_COMMIT=bd71d23ca5adee2f72cbd0bc305adf01310025ad
# The commit of fivetime/ntirpc that GANESHA_COMMIT has as src/libntirpc.
ARG NTIRPC_COMMIT=857e6f163e503947b59e202c88e82cf948dfe550

RUN printf '[ceph-devel]\nname=ceph-devel\nbaseurl=https://download.ceph.com/rpm-%s/el9/x86_64/\ngpgcheck=0\nenabled=1\n' \
        "${CEPH_DEVEL_VERSION}" > /etc/yum.repos.d/ceph-devel.repo && \
    dnf install -y --setopt=install_weak_deps=0 --enablerepo=crb \
        gcc gcc-c++ make cmake bison flex git-core \
        libcephfs-devel-${CEPH_DEVEL_VERSION} librados-devel-${CEPH_DEVEL_VERSION} \
        userspace-rcu-devel openssl-devel dbus-devel krb5-devel \
        libnfsidmap-devel libblkid-devel libcap-devel libacl-devel \
        libuuid-devel libattr-devel && \
    dnf clean all

# The libcephfs of the base image has CEPH_RECLAIM_LOCKS, with which the MDS
# keeps the file locks of a server that restarts; the libcephfs-devel of the
# release does not know the flag. The base image brings the header that goes
# with its library, and FSAL_CEPH is built without the feature unless it sees
# the flag there.
RUN cp /usr/share/ceph/fivetime/libcephfs.h /usr/include/cephfs/libcephfs.h && \
    grep -q 'define CEPH_RECLAIM_LOCKS' /usr/include/cephfs/libcephfs.h

RUN git init -q /src && cd /src && \
    git remote add origin "${GANESHA_REPO}" && \
    git fetch -q --depth 1 origin "${GANESHA_COMMIT}" && \
    git checkout -q FETCH_HEAD && \
    git submodule update -q --init --depth 1 src/libntirpc && \
    test "$(git rev-parse HEAD)" = "${GANESHA_COMMIT}" && \
    test "$(git -C src/libntirpc rev-parse HEAD)" = "${NTIRPC_COMMIT}"

# QoS (per-export and per-client rate limits) is off unless built in. It does not
# build without the cluster QoS option too; cluster QoS stays off as long as
# NFS_CORE_PARAM has no Cluster_Members.
RUN mkdir /build && cd /build && \
    cmake /src/src -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/usr \
        -DUSE_TLS=ON -DUSE_OPENSSL=ON -DUSE_TAILSCALE_IDENTITY=OFF \
        -DUSE_FSAL_CEPH=ON -DUSE_RADOS_RECOV=ON -DRADOS_URLS=ON \
        -DUSE_DBUS=ON -DUSE_GSS=ON -DUSE_ACL_MAPPING=ON \
        -DUSE_NFS3=OFF -DUSE_NLM=OFF -DUSE_RQUOTA=OFF -DUSE_9P=OFF \
        -DUSE_FSAL_RGW=OFF -DUSE_FSAL_GLUSTER=OFF -DUSE_FSAL_GPFS=OFF \
        -DUSE_FSAL_XFS=OFF -DUSE_FSAL_LUSTRE=OFF -DUSE_FSAL_KVSFS=OFF \
        -DUSE_FSAL_PROXY_V4=OFF -DUSE_FSAL_PROXY_V3=OFF -DUSE_FSAL_NULL=OFF \
        -DUSE_FSAL_MEM=OFF -DUSE_FSAL_VFS=OFF -DUSE_FSAL_SAUNAFS=OFF \
        -DUSE_ADMIN_TOOLS=OFF -DUSE_GUI_ADMIN_TOOLS=OFF -DUSE_MONITORING=OFF \
        -DUSE_LTTNG=OFF -DUSE_UNWIND=OFF -DUSE_MAN_PAGE=OFF -DUSE_KMIP=OFF \
        -DUSE_GRPC=OFF \
        -DENABLE_QOS=ON -DENABLE_CLUSTER_QOS=ON && \
    make -j"$(nproc)" && make install DESTDIR=/out && \
    install -D -m 0644 /src/src/scripts/ganeshactl/org.ganesha.nfsd.conf \
        /out/etc/dbus-1/system.d/org.ganesha.nfsd.conf

FROM ${CEPH_IMAGE}
ARG GANESHA_COMMIT=bd71d23ca5adee2f72cbd0bc305adf01310025ad
# The packaged Ganesha goes first, so that no file of it is left beside the
# new one. NFSv3, NLM and the RGW FSAL go with it and are not built.
RUN rpm -qa 'nfs-ganesha*' libntirpc | xargs rpm -e --nodeps && \
    ! test -e /usr/bin/ganesha.nfsd
COPY --from=build /out/ /
RUN ldconfig && mkdir -p /run/ganesha /var/log/ganesha /var/lib/nfs/ganesha && \
    ganesha.nfsd -v | grep -q 'Release = V15' && \
    grep -qa max_export_combined_bw /usr/lib64/libganesha_nfsd.so.* && \
    test -x /usr/bin/ganesha-rados-grace && \
    test -e /usr/lib64/ganesha/libfsalceph.so && \
    grep -qa 'The MDS holds the locks of the previous session' /usr/lib64/ganesha/libfsalceph.so && \
    grep -qa 'session_timeout' /usr/lib64/ganesha/libfsalceph.so && \
    ! ldd /usr/bin/ganesha.nfsd /usr/lib64/ganesha/libfsalceph.so | grep 'not found'
LABEL org.opencontainers.image.source="https://github.com/fivetime/nfs-ganesha" \
      org.opencontainers.image.revision="${GANESHA_COMMIT}"
