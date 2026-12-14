FROM ghcr.io/openads-project/monitoring:v26.12.8

ARG VERSION=""
LABEL org.opencontainers.image.source="https://github.com/openads-project/openadstack" \
      org.opencontainers.image.url="https://github.com/openads-project/openadstack/tree/main/demo/utils/demo-data" \
      org.opencontainers.image.description="Recorded ROS 2 bag for the OpenADStack demos, with the ROS 2 runtime for playback" \
      org.opencontainers.image.version="${VERSION}"

WORKDIR /data

COPY . /data/

RUN test -f /data/metadata.yaml
