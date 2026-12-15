FROM node:22-alpine

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=8787
ENV HOST=0.0.0.0
ENV ELD_DATA_DIR=/app/data

ARG GIT_COMMIT=""
ARG GIT_BRANCH="main"
ARG GIT_COMMIT_DATE=""
ARG BUILD_TIME=""

ENV APP_COMMIT=${GIT_COMMIT}
ENV APP_BRANCH=${GIT_BRANCH}
ENV APP_COMMIT_DATE=${GIT_COMMIT_DATE}
ENV BUILD_TIME=${BUILD_TIME}

# Copy package manifests for dependency installation
COPY package*.json ./

# Install only production dependencies
RUN npm ci --omit=dev

# Copy server source and static admin UI
COPY server.js ./
COPY src ./src
COPY public ./public
COPY scripts ./scripts

# Ensure persistent data directory exists
RUN mkdir -p /app/data

EXPOSE 8787

CMD ["node", "server.js"]
