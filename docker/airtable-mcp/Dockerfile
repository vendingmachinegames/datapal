FROM python:3.13-slim

ENV NODE_MAJOR=22

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates gnupg \
 && curl -fsSL https://deb.nodesource.com/setup_${NODE_MAJOR}.x | bash - \
 && apt-get install -y --no-install-recommends nodejs \
 && rm -rf /var/lib/apt/lists/*

RUN npm install -g airtable-mcp-server@1.13.0 \
 && pip install --no-cache-dir mcpo

ENV PORT=8000
EXPOSE 8000

# mcpo runs airtable-mcp-server as a stdio subprocess and exposes it as
# an OpenAPI HTTP server. AIRTABLE_API_KEY is read by airtable-mcp-server
# from env; MCPO_API_KEY is the bearer token mcpo demands from clients.
CMD ["sh", "-c", "exec mcpo --host 0.0.0.0 --port ${PORT} --api-key \"${MCPO_API_KEY:?MCPO_API_KEY is required}\" -- airtable-mcp-server"]
