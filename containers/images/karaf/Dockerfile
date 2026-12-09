FROM sourcemation/rocky-9:latest
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ARG BUILD_DATE
ARG TARGETARCH

LABEL name="apache-karaf" \
      vendor="Linux Polska" \
      url="https://linuxpolska.com/en/"\
      licenses="Apache-2.0" \
      created="$BUILD_DATE" \
      architecture="$TARGETARCH" \
      summary="Apache Karaf on EL9 Container" \
      description="Provides Apache Karaf on Rocky Linux 9 Container" \
      version="4.5.0" \
      org.opencontainers.image.source="https://github.com/Sourcemation/images" \
      io.k8s.display-name="Apache Karaf on EL9 Container" \
      io.k8s.description="Provides Apache Karaf on Rocky Linux 9 Container" \
      io.openshift.tags="karaf rockylinux"


RUN dnf -y install java-21-openjdk-headless gnupg2 procps-ng && dnf clean all && rm -rf /var/cache/dnf && \
    ln -sfn /usr/lib/jvm/jre-21-openjdk /usr/lib/jvm/jre-11-openjdk && \
    ln -sfn /usr/lib/jvm/jre-21-openjdk /usr/lib/jvm/jre-17-openjdk


# Karaf environment variables with PATH
ENV KARAF_INSTALL_PATH /opt
ENV KARAF_HOME $KARAF_INSTALL_PATH/apache-karaf
ENV KARAF_EXEC exec
ENV PATH $PATH:$KARAF_HOME/bin
ENV JAVA_HOME /usr/lib/jvm/jre-21-openjdk

ENV KARAF_VERSION=4.5.0

RUN set -euo pipefail; cd /opt; \
    curl -LO https://archive.apache.org/dist/karaf/KEYS && \
    gpg --import KEYS && \
    curl -LO https://archive.apache.org/dist/karaf/${KARAF_VERSION}/apache-karaf-${KARAF_VERSION}.tar.gz && \
    curl -LO https://archive.apache.org/dist/karaf/${KARAF_VERSION}/apache-karaf-${KARAF_VERSION}.tar.gz.asc && \
    gpg --verify apache-karaf-${KARAF_VERSION}.tar.gz.asc apache-karaf-${KARAF_VERSION}.tar.gz && \
    tar -xzf apache-karaf-${KARAF_VERSION}.tar.gz && \
    mv apache-karaf-${KARAF_VERSION} apache-karaf && \
    rm -f apache-karaf-${KARAF_VERSION}.tar.gz apache-karaf-${KARAF_VERSION}.tar.gz.asc KEYS

RUN set -x && \
  ln -s $KARAF_INSTALL_PATH/apache-karaf* $KARAF_HOME

RUN echo "karaf: $KARAF_VERSION" >> /var/tmp/sourcemation.yml

EXPOSE 8101 1099 44444 8181 9999
CMD ["karaf", "run"]
