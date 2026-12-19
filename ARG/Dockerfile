ARG version
FROM almalinux:${version:-9}
RUN useradd roboshop
RUN mkdir /app
WORKDIR /app
ARG  author="prudhvi" \
     course="docker" \
     duration="10hr" 
ENV course="aiops" \
    trainer="shivakumar" \
    duration="120hrs"      
RUN dnf install nginx -y
RUN rm -rf /usr/share/html/*
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
USER roboshop
CMD ["nginx", "-g", "deamon off;"]