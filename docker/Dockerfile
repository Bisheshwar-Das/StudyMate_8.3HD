# docker/Dockerfile

# Use Node.js base image
FROM node:18-alpine

# Set working directory
WORKDIR /usr/src/app

# Copy backend package files and install dependencies
COPY backend/package*.json ./
RUN npm install --production

# Copy backend source files
COPY backend/ ./

# Copy frontend static files
COPY frontend/ ./frontend

# Expose the port your app uses
ENV PORT=3000
EXPOSE 3000

# Start the backend server
CMD ["node", "app.js"]
