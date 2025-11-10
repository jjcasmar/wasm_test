
FROM mcr.microsoft.com/devcontainers/cpp:1-ubuntu-24.04
# FROM ubuntu:24.04
# FROM nvcr.io/nvidia/driver:550-5.15.0-1067-nvidia-ubuntu22.04

RUN apt-get update --fix-missing
RUN apt-get upgrade -y
RUN apt-get install -y \
  software-properties-common \
  zsh \
  gdb \
  wget \
  gpg \
  build-essential \
  python3-full \
  python3-pip  \
  git-lfs \
  gcc \
  zsh \
  libglfw3-wayland 
  

RUN apt-get purge -y --auto-remove llvm clang python3-lldb-14
RUN wget https://apt.llvm.org/llvm.sh
RUN chmod +x llvm.sh
RUN ./llvm.sh 18 all

RUN apt-get install -y libomp-18-dev

# RUN add-apt-repository -y ppa:git-core/ppa
# RUN apt-get update
# RUN apt-get install -y git git-lfs

# RUN update-alternatives --install /usr/bin/clang-tidy clang-tidy /usr/bin/clang-tidy-18 18

# RUN create_env.sh

# ENV PATH=/home/dev/.local/bin:$PATH

RUN python3 -m venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH
RUN pip install conan \
  cmake \
  meshio \
  polyscope \
  numpy \
  scipy \
  libigl \
  cmake-format \
  clang-format \
  clang-tidy \
  clangd \
  nanobind
# ENV export PATH=/.venv/bin:$PATH

ARG USERNAME=vscode

ENV CONAN_HOME /conan2

RUN SNIPPET="autoload -Uz add-zsh-hook; append_history() { fc -W }; add-zsh-hook precmd append_history; export HISTFILE=/commandhistory/.zsh_history" \
  && mkdir /commandhistory \
  && mkdir /conan2 \
  # && touch /home/$USERNAME/.zshrc \
  && touch /commandhistory/.zsh_history \
  && echo "$SNIPPET" >> "/home/$USERNAME/.zshrc"

# Fetch code CLI in case someone wants to setup a tunnel
RUN curl -Lk 'https://code.visualstudio.com/sha/download?build=stable&os=cli-alpine-x64' --output vscode_cli.tar.gz
RUN tar -xf vscode_cli.tar.gz 
