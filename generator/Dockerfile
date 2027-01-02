FROM docker.io/library/python:3.12.11-slim@sha256:47ae396f09c1303b8653019811a8498470603d7ffefc29cb07c88f1f8cb3d19f

RUN groupadd --system --gid 65534 appgroup 2>/dev/null || true

WORKDIR /app
COPY --chown=65534:65534 generator.py /app/generator.py

USER 65534:65534

CMD ["python", "-u", "/app/generator.py"]