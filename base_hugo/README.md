# base_hugo

[![Docker image](https://img.shields.io/badge/docker-latest-blue.svg)](https://harbor.windmaker.net/harbor/projects/2/repositories/base_hugo)

This image is based on [base_golang_1_27 image](/base_golang_1_27) and comes with Hugo installed.


Packages installed:
- rsync (3.5.2+ds1-2ubuntu0.26.04.1)
- hugo (0.170.1)
- ca-certificates (20261130ubuntu0.26.04.1)
- openssh-client (1:10.2p1-2ubuntu3.8)
- openssl (3.5.5-1ubuntu3.7)

Additional features:
- Added ssh and rsync packages for deployment purposes.
- dart-sass is also installed, check CI config.