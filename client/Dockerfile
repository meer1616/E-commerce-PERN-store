# FROM node:16

# WORKDIR /usr/src/app

# COPY . .

# RUN npm ci --no-audit --legacy-peer-deps || npm ci --no-audit --legacy-peer-deps --maxsockets 1

# RUN npm run build

# RUN npm install -g serve

# EXPOSE 3000

# CMD ["serve", "dist"]

FROM node:16

WORKDIR /usr/src/app

# Copy the app's source code
COPY . .

# Add the VITE_API_URL environment variable during build
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL

# Install dependencies
RUN npm ci --no-audit --legacy-peer-deps || npm ci --no-audit --legacy-peer-deps --maxsockets 1

# Run the Vite build process
# RUN npm run build

# Install 'serve' to serve the built frontend app
# RUN npm install -g serve

EXPOSE 3000

CMD ["npm", "start"]
