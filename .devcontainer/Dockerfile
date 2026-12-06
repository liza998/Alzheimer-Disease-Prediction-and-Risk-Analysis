FROM nvidia/cuda:12.1.0-cudnn8-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

ENV NVIDIA_VISIBLE_DEVICES=all
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility

SHELL ["/bin/bash", "-c"]

# -------------------------
# SYSTEM SETUP
# -------------------------
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    python3-venv \
    python3-dev \
    python3-distutils \
    build-essential \
    git \
    curl \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Upgrade pip (correct way)
RUN pip3 install --upgrade pip setuptools wheel

# Alias python
RUN ln -s /usr/bin/python3 /usr/bin/python

WORKDIR /workspace

# -------------------------
# INSTALL DEPENDENCIES
# -------------------------
COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

# TensorFlow (GPU auto)
RUN pip install tensorflow

# PyTorch CUDA 12.1
RUN pip install torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/cu121

# Jupyter
RUN pip install ipykernel
RUN python -m ipykernel install --user --name=ml-env --display-name "Python (ML GPU)"

CMD ["bash"]