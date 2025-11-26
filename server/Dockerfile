# Imagen Node en el proyecto se usa v20.19.2
FROM node:20-alpine

WORKDIR /app

# Instalar dependencias
#Instala ["package.json", "package-lock.json*", "./"]
COPY package*.json ./

# Instalar solo dependencias de producción
RUN npm ci --only=production

# Copiar el resto del código de la aplicación
COPY . .

# Exponer el puerto en el que la aplicación escuchará
EXPOSE 5000

ENV NODE_ENV=production
ENV PORT=5000

# Comando para iniciar la aplicación
CMD ["node", "server.js"]

