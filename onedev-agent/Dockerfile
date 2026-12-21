ARG UPSTREAM_DIGEST=sha256:a2618404650a54a13a5453db91014002065eed088390d54c6f43805c5d27e16d
FROM 1dev/agent@${UPSTREAM_DIGEST}

RUN apt-get update \
    && apt-get install -y --no-install-recommends jq \
    && rm -rf /var/lib/apt/lists/*

COPY run.sh /run.sh
RUN chmod +x /run.sh

CMD ["/run.sh"]
