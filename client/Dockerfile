#Etapa de Compilación
# Imagen Node en el proyecto se usa v20.19.2 
FROM node:20-alpine AS build-stage

WORKDIR /app

# Instalar dependencias
#Instala ["package.json", "package-lock.json*", "./"]
COPY package*.json ./

# Instalar solo dependencias de producción
RUN npm ci

# Copiar el resto del código de la aplicación
COPY . .

# Recibir el argumento desde docker-compose
ARG VITE_API_URL

# Convertir a variable de entorno
ENV VITE_API_URL=$VITE_API_URL

RUN npm run build

#Etapa de Producción
FROM nginx:alpine AS production-stage

#Copia los archivos compilados, como se usa vite, entonces se copian los archivos de la carpeta dist
COPY --from=build-stage /app/dist /usr/share/nginx/html

# Copiar configuración personalizada de Nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Exponer puerto 80
EXPOSE 80

# Comando para iniciar Nginx
CMD ["nginx", "-g", "daemon off;"]