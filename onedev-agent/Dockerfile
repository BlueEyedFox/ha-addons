ARG UPSTREAM_DIGEST=sha256:0d704c63cceb0e01cfc4cc7f37ce9bbbe4f9ace1b7b64a846b29c77c3240704f
FROM 1dev/agent@${UPSTREAM_DIGEST}

RUN apt-get update \
    && apt-get install -y --no-install-recommends jq \
    && rm -rf /var/lib/apt/lists/*

COPY run.sh /run.sh
RUN chmod +x /run.sh

CMD ["/run.sh"]
