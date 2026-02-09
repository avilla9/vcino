FROM node:18-alpine AS base

FROM base AS builder
WORKDIR /app
COPY . .
RUN npm install -g pnpm && pnpm install
RUN pnpm build --filter=@vcino/management-web...

FROM base AS runner
WORKDIR /app
COPY --from=builder /app .
CMD ["pnpm", "start", "--filter=@vcino/management-web"]
