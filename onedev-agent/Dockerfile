ARG UPSTREAM_DIGEST=sha256:f8de0c5710217d66411832e8a568e1cfa0dc021f227e69bb6608ea7111e429f8
FROM 1dev/agent@${UPSTREAM_DIGEST}

RUN apt-get update \
    && apt-get install -y --no-install-recommends jq \
    && rm -rf /var/lib/apt/lists/*

COPY run.sh /run.sh
RUN chmod +x /run.sh

CMD ["/run.sh"]
