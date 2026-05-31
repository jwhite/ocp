FROM node:24-bookworm-slim

RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates git curl tini && \
    rm -rf /var/lib/apt/lists/*

# Install Claude Code CLI globally (needed for `claude auth login` + proxy upstream)
RUN npm install -g @anthropic-ai/claude-code

WORKDIR /app

# OCP has zero runtime deps (Node built-ins only) so we just COPY the repo.
COPY . .

RUN ln -sf /app/ocp /usr/local/bin/ocp

ENV CLAUDE_PROXY_PORT=3456 \
    CLAUDE_BIND=0.0.0.0 \
    HOME=/home/ocp

# Non-root user with predictable HOME for ~/.anthropic and ~/.ocp persistence.
RUN useradd --create-home --shell /bin/bash --home-dir /home/ocp ocp && \
    chown -R ocp:ocp /home/ocp /app

USER ocp

EXPOSE 3456

ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "server.mjs"]
