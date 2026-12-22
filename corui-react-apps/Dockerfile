# setup Source NODE Image with temprory stage 
FROM node:22-slim AS builer

# setup a Content path data
WORKDIR /app 

# Copy Source content in image 
COPY . /app/

# Build content and Install 
RUN npm Install 
RUN npm run build 

# Base Container Image of web
FROM nginx:latest 

# Copy Build from stage to Web
COPY --from=builder /app/build/ /usr/share/nginx/html/

# Expose port of container 
EXPOSE 80