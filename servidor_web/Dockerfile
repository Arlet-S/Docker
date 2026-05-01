# 1. Usamos una imagen ligera de Nginx
FROM nginx:alpine

# 2. Copiamos nuestra página web a la carpeta que Nginx usa por defecto
COPY index.html /usr/share/nginx/html/index.html

# 3. Exponemos el puerto 80 (el estándar para web)
EXPOSE 80