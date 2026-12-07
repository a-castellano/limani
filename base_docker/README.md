# base_docker

[![Docker image](https://img.shields.io/badge/docker-latest-blue.svg)](https://harbor.windmaker.net/harbor/projects/2/repositories/base_docker)

This image is based on [base image](/base) and comes with docker and docker utils installed.


Packages installed:
- containerd.io (2.4.2-4~ubuntu.26.04~resolute)
- docker-ce (5:29.10.1-1~ubuntu.26.04~resolute)
- git-crypt (0.8.0-1)
- docker-buildx-plugin (0.39.1-1~ubuntu.26.04~resolute)
- docker-ce-cli (5:29.10.1-1~ubuntu.26.04~resolute)
- docker-build (0.5-1)
- ca-certificates (20261130ubuntu0.26.04.1)

Additional features:
- Useful for docker in docker scenarios.