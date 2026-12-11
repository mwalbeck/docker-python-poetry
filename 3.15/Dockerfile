FROM python:3.15.3-slim@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d

# renovate: datasource=pypi depName=poetry versioning=semver
ENV POETRY_VERSION=2.5.2

RUN set -ex; pip install --no-cache-dir poetry==$POETRY_VERSION;

CMD [ "poetry" ]
