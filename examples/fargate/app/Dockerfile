# Keep both stages on the same Node major. Renovate keeps these tags current.
FROM node:26-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33 AS builder

WORKDIR /app

COPY package.json package-lock.json index.ts ./

RUN npm ci
RUN npx esbuild --bundle index.ts --target="node24" --platform="node" --outfile="index.js"

FROM node:26-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33
COPY --from=builder /app/index.js /app/index.js
EXPOSE 80
CMD ["node", "/app/index.js"]
