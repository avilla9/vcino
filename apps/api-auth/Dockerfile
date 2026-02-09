FROM node:18-alpine AS base

FROM base AS builder
WORKDIR /app
COPY . .
RUN npm install -g pnpm && pnpm install
RUN pnpm build --filter=@vcino/auth-service...

FROM base AS runner
WORKDIR /app
COPY --from=builder /app .
CMD ["node", "apps/auth-service/dist/main"]
