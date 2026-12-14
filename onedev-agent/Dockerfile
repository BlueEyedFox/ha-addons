ARG UPSTREAM_DIGEST=sha256:a587974bdedd61a0d46d03c3918e1a53ff1c7189704ce5d4e72e0ac35cc147ad
FROM 1dev/agent@${UPSTREAM_DIGEST}

RUN apt-get update \
    && apt-get install -y --no-install-recommends jq \
    && rm -rf /var/lib/apt/lists/*

COPY run.sh /run.sh
RUN chmod +x /run.sh

CMD ["/run.sh"]
