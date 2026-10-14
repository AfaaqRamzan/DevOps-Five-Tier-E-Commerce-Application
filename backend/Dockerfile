FROM node:25.5-alpine AS base
WORKDIR /app
RUN apk add --no-cache dumb-init

# 1. Install all dependencies and generate Prisma
FROM base AS deps
COPY package*.json ./
COPY prisma ./prisma/
RUN npm install
RUN npx prisma generate

# 2. DEV STAGE: Used for hot-reload development
FROM deps AS dev
ENV NODE_ENV=development
COPY . .
CMD ["npm", "run", "dev"]


# 3. BUILD STAGE: Compile Tyepscript
FROM deps AS builder
COPY . .
RUN npm run build

# 4. PRODUCTION STAGE: Lean, Secure Runtime
FROM base AS production
ENV NODE_ENV=production

COPY package*.json ./
COPY prisma ./prisma/
RUN npm install --omit=dev
RUN npx prisma generate

COPY --from=builder /app/dist ./dist

# COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma
# COPY --from=builder /app/node_modules/@prisma/client ./node_modules/@prisma/client

COPY --from=builder /app/prisma.config.ts ./prisma.config.ts

RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001
RUN chown -R nodejs:nodejs /app
USER nodejs

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=40s \
  CMD node -e "require('http').get('http://localhost:3000/api/v1/health', r => process.exit(r.statusCode === 200 ? 0 : 1))"
  
ENTRYPOINT ["dumb-init","--"]
CMD ["node", "dist/src/main.js"]