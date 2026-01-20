ARG BASE_IMAGE=nvcr.io/nvidia/cuda:12.6.3-devel-ubuntu20.04

FROM ${BASE_IMAGE} as base
ARG TARGETARCH

# 1. PREVENT INTERACTIVE PROMPTS & SET TIMEZONE
ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Etc/UTC

ENV SHELL=/bin/bash

# 1. Install prerequisites and add Deadsnakes PPA (for Python 3.9)
RUN apt-get update && apt-get install -yqq --no-install-recommends \
        software-properties-common \
        curl \
    && add-apt-repository ppa:deadsnakes/ppa \
    && apt-get update

# 2. Install Python 3.9 and system dependencies
# We install python3.9-distutils which is REQUIRED for get-pip.py
# We keep python3-pip/dev out of apt to avoid 3.8 bloat/conflicts
RUN apt-get install -yqq --no-install-recommends \
        git \
        git-lfs \
        vim \
        gcc \
        python3.9 \
        python3.9-dev \
        python3.9-venv \
        python3.9-distutils \
        nvtop \
    && rm -rf /var/lib/apt/lists/*

# 3. Set Python 3.9 as the default 'python3' and 'python'
# WARNING: Do not 'apt remove python3' (3.8) as it breaks system tools like add-apt-repository.
# Instead, we use update-alternatives to force the system to use 3.9 by default.
RUN update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.9 1 \
    && update-alternatives --set python3 /usr/bin/python3.9 \
    && ln -sf /usr/bin/python3.9 /usr/bin/python

# 4. Install pip for Python 3.9 using get-pip.py
# This bypasses the "ensurepip is disabled" error
RUN curl -sS https://bootstrap.pypa.io/get-pip.py | python3.9 \
    && pip3 install --no-cache-dir --upgrade pip setuptools wheel

ENV SHELL=/bin/bash
ENV JUPYTER_PORT=8888

# Install jupyterlab
RUN pip3 install jupyterlab==4.1.2
RUN pip3 install torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu126

# Disable the announcement banner
RUN /usr/local/bin/jupyter labextension disable "@jupyterlab/apputils-extension:announcements"

ARG BUILD_TIMESTAMP

# Base environment labels
LABEL com.nvidia.workbench.application.jupyterlab.class="webapp"
LABEL com.nvidia.workbench.application.jupyterlab.health-check-cmd="[ \\$(echo url=\\$(jupyter lab list | head -n 2 | tail -n 1 | cut -f1 -d' ' | grep -v 'Currently' | sed \"s@/?@/lab?@g\") | curl -o /dev/null -s -w '%{http_code}' --config -) == '200' ]"
LABEL com.nvidia.workbench.application.jupyterlab.timeout-seconds="90"
LABEL com.nvidia.workbench.application.jupyterlab.start-cmd="jupyter lab --allow-root --port $JUPYTER_PORT --ip 0.0.0.0 --no-browser --NotebookApp.base_url=\$PROXY_PREFIX --NotebookApp.default_url=/lab --NotebookApp.allow_origin='*'"
LABEL com.nvidia.workbench.application.jupyterlab.webapp.port="$JUPYTER_PORT"
LABEL com.nvidia.workbench.application.jupyterlab.stop-cmd="jupyter lab stop $JUPYTER_PORT"
LABEL com.nvidia.workbench.application.jupyterlab.type="jupyterlab"
LABEL com.nvidia.workbench.application.jupyterlab.webapp.url-cmd="jupyter lab list | head -n 2 | tail -n 1 | cut -f1 -d' ' | grep -v 'Currently'"
LABEL com.nvidia.workbench.application.jupyterlab.webapp.autolaunch="true"
LABEL com.nvidia.workbench.build-timestamp="${BUILD_TIMESTAMP}"
LABEL com.nvidia.workbench.cuda-version="12.6"
LABEL com.nvidia.workbench.description="A Ubuntu20.04 Base with CUDA 12.6"
LABEL com.nvidia.workbench.entrypoint-script=""
LABEL com.nvidia.workbench.image-version="1.0.0"
LABEL com.nvidia.workbench.labels="cuda12.6"
LABEL com.nvidia.workbench.name="Pytorch 2.6.0 with CUDA 12.6"
LABEL com.nvidia.workbench.os="linux"
LABEL com.nvidia.workbench.os-distro="ubuntu"
LABEL com.nvidia.workbench.os-distro-release="20.04"
LABEL com.nvidia.workbench.package-manager.apt.binary="/usr/bin/apt"
LABEL com.nvidia.workbench.package-manager.apt.installed-packages="curl git git-lfs vim nvtop nano gcc python3.9 python3.9-dev python3.9-venv python3.9-distutils"
LABEL com.nvidia.workbench.package-manager.pip.binary="/usr/bin/pip"
LABEL com.nvidia.workbench.package-manager.pip.installed-packages="jupyterlab==4.1.2 torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0"
LABEL com.nvidia.workbench.programming-languages="python3.9"
LABEL com.nvidia.workbench.schema-version="v2"