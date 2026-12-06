ARG K8S_VERSION=1.37.0
ARG FLUX_VERSION=2.8.8
ARG BAO_VERSION=2.7.2
ARG KIND_VERSION=0.31.0
ARG DOCKER_VERSION=29.10
ARG HELM_VERSION=4.3
ARG CILIUM_CLI_VERSION=0.19.0
ARG HUBBLE_CLI_VERSION=1.19.3
ARG CERTMANAGER_CLI_VERSION=1.12.17
ARG KUBE_BENCH_VERSION=0.15.6
ARG KUBESCAPE_VERSION=4.0.9
ARG COSIGN_VERSION=3.1.1

# Hack stages since 'COPY --from' cannot expand env
FROM alpine/kubectl:${K8S_VERSION} AS kubectl
FROM fluxcd/flux-cli:v${FLUX_VERSION} AS flux
FROM openbao/openbao:${BAO_VERSION} AS bao
FROM alpine/helm:${HELM_VERSION} AS helm
FROM docker:${DOCKER_VERSION} AS docker
FROM aquasec/kube-bench:v${KUBE_BENCH_VERSION} as kube-bench
FROM ghcr.io/sigstore/cosign/cosign:v${COSIGN_VERSION} as cosign

# ---

FROM ubuntu:latest AS curl

RUN apt-get update \
    && apt-get install -y curl vim

# ---

FROM curl AS kind

# Need to redefine already defined args for the stages for them to work
ARG TARGETARCH
ARG KIND_VERSION

RUN curl --silent --show-error --fail --location --remote-name-all https://github.com/kubernetes-sigs/kind/releases/download/v${KIND_VERSION}/kind-linux-${TARGETARCH}{,.sha256sum} \
    && sha256sum --check kind-linux-${TARGETARCH}.sha256sum \
    && install -o root -g root -m 0755 kind-linux-${TARGETARCH} /usr/local/bin/kind

# ---

FROM curl AS cilium

ARG TARGETARCH
ARG CILIUM_CLI_VERSION

RUN curl --silent --show-error --fail --location --remote-name-all https://github.com/cilium/cilium-cli/releases/download/v${CILIUM_CLI_VERSION}/cilium-linux-${TARGETARCH}.tar.gz{,.sha256sum} \
    && sha256sum --check cilium-linux-${TARGETARCH}.tar.gz.sha256sum \
    && tar xzvfC cilium-linux-${TARGETARCH}.tar.gz /usr/local/bin

# ---

FROM curl AS hubble

ARG TARGETARCH
ARG HUBBLE_CLI_VERSION

RUN curl --silent --show-error --fail --location --remote-name-all https://github.com/cilium/hubble/releases/download/v${HUBBLE_CLI_VERSION}/hubble-linux-${TARGETARCH}.tar.gz{,.sha256sum} \
    && sha256sum --check hubble-linux-${TARGETARCH}.tar.gz.sha256sum \
    && tar xzvfC hubble-linux-${TARGETARCH}.tar.gz /usr/local/bin

# ---

FROM curl AS cmctl

ARG TARGETARCH
ARG CERTMANAGER_CLI_VERSION

RUN curl --silent --show-error --fail --location --remote-name-all https://github.com/cert-manager/cert-manager/releases/download/v${CERTMANAGER_CLI_VERSION}/cmctl-linux-${TARGETARCH}.tar.gz \
    && tar xzf cmctl-linux-${TARGETARCH}.tar.gz \
    && mv cmctl /usr/local/bin

# ---

FROM curl AS kubescape

ARG TARGETARCH
ARG KUBESCAPE_VERSION

RUN curl --silent --show-error --fail --location --remote-name-all https://github.com/kubescape/kubescape/releases/download/v${KUBESCAPE_VERSION}/{kubescape_${KUBESCAPE_VERSION}_linux_${TARGETARCH}.tar.gz,checksums.sha256} \
    && sha256sum --check --ignore-missing checksums.sha256 \
    && tar xzf kubescape_${KUBESCAPE_VERSION}_linux_${TARGETARCH}.tar.gz \
    && mv kubescape /usr/local/bin

# ---

FROM curl

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y \
        bash-completion \
        curl \
        git \
        inotify-tools \
        make \
        locales \
        python3 \
        rsync \
        vim \
    && locale-gen en_US.UTF-8

COPY --from=kube-bench /usr/local/bin/kube-bench /usr/local/bin/
COPY --from=kube-bench /opt/kube-bench/cfg /opt/kube-bench/cfg
COPY --from=kubescape /usr/local/bin/kubescape /usr/local/bin/
COPY --from=kubectl /usr/local/bin/kubectl /usr/local/bin/
COPY --from=cilium /usr/local/bin/cilium /usr/local/bin/
COPY --from=hubble /usr/local/bin/hubble /usr/local/bin/
COPY --from=docker /usr/local/bin/docker /usr/local/bin/
COPY --from=cmctl /usr/local/bin/cmctl /usr/local/bin/
COPY --from=kind /usr/local/bin/kind /usr/local/bin/
COPY --from=flux /usr/local/bin/flux /usr/local/bin/
COPY --from=cosign /ko-app/cosign /usr/local/bin/
COPY --from=helm /usr/bin/helm /usr/local/bin/
COPY --from=bao /bin/bao /usr/local/bin/

# Add bash completion scripts
RUN kind completion bash > /etc/bash_completion.d/kind \
    && kube-bench completion bash > /etc/bash_completion.d/kubebench \
    && kubescape completion bash > /etc/bash_completion.d/kubescape \
    && kubectl completion bash > /etc/bash_completion.d/kubectl \
    && cilium completion bash > /etc/bash_completion.d/cilium \
    && cosign completion bash > /etc/bash_completion.d/cosign \
    && hubble completion bash > /etc/bash_completion.d/hubble \
    && cmctl completion bash > /etc/bash_completion.d/cmctl \
    && flux completion bash > /etc/bash_completion.d/flux \
    && helm completion bash > /etc/bash_completion.d/helm \
    && bao -autocomplete-install \
    && curl --fail -o /etc/bash_completion.d/docker -L \
      https://raw.githubusercontent.com/docker/docker-ce/master/components/cli/contrib/completion/bash/docker \
    && cp /etc/skel/.bashrc /root/.bashrc \
    && mkdir -p ~/.kube \
    && curl --fail -o ~/.kube/aliases \
      https://raw.githubusercontent.com/ahmetb/kubectl-aliases/master/.kubectl_aliases \
    && echo "test -f ~/.kube/aliases && source ~/.kube/aliases" >> ~/.bashrc \
    && echo "complete -F __start_kubectl k" >>~/.bashrc

ENTRYPOINT ["/bin/bash"]
