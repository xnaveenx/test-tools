FROM mongo:6

RUN apt-get update && \
    apt-get install -y libyaml-cpp-dev && \
    apt-get upgrade -y && \
    rm -rf /var/lib/apt/lists/*

COPY . /