# syntax=docker/dockerfile:1.7
# SoftHSM2 signing environment (software token, see docs/pkcs11-softhsm.md).
FROM debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0
# Package versions follow the pinned base image digest; Dependabot bumps the digest.
# hadolint ignore=DL3008
RUN apt-get update \
 && apt-get install -y --no-install-recommends softhsm2 opensc python3 python3-venv ca-certificates \
 && rm -rf /var/lib/apt/lists/* \
 && useradd --uid 10001 --create-home signer \
 && install -d -o 10001 -g 10001 -m 0700 /state
COPY requirements.txt /tmp/requirements.txt
RUN python3 -m venv /opt/venv \
 && /opt/venv/bin/pip install --no-cache-dir --require-hashes --only-binary=:all: -r /tmp/requirements.txt
ENV PATH=/opt/venv/bin:$PATH \
    SOFTHSM2_CONF=/home/signer/softhsm2.conf \
    PKCS11_MODULE=/usr/lib/softhsm/libsofthsm2.so \
    PYTHONDONTWRITEBYTECODE=1
USER 10001:10001
WORKDIR /work
# Explicit file list, root owned: read-only for the signer user.
COPY build_update.py verify_update.py init-token.sh run-demo.sh /work/
COPY bastion_update/ /work/bastion_update/
COPY tests/ /work/tests/
ENTRYPOINT ["/work/run-demo.sh"]
