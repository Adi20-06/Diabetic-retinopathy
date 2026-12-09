FROM node:22-slim
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

# Next.js bakes this address into the site when it is built
ARG NEXT_PUBLIC_API_URL=http://localhost:8000
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL

RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]