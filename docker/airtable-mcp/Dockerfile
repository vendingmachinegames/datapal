FROM node:22-alpine

RUN npm install -g airtable-mcp-server@1.13.0

ENV MCP_TRANSPORT=http
ENV PORT=3000
EXPOSE 3000

CMD ["airtable-mcp-server"]
