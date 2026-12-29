# Keep both stages on the same Node major. Renovate keeps these tags current.
FROM node:24-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f AS builder

WORKDIR /app

COPY package.json package-lock.json index.ts ./

RUN npm ci
RUN npx esbuild --bundle index.ts --target="node24" --platform="node" --outfile="index.js"

FROM node:24-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f
COPY --from=builder /app/index.js /app/index.js
EXPOSE 80
CMD ["node", "/app/index.js"]
