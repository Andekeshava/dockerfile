FROM almalinux:9
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/html/*
COPY dockerfile/qi /usr/share/nginx/html/
CMD ["nginx","-g","deamon off;"]