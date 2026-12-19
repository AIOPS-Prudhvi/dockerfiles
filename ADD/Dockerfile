https://github.com/AIOPS-Prudhvi/roboshop-dev-infra/blob/main/00-vpc/main.tf

FROM almalinux:9
LABEL author="prudhvi" \
      course="docker" \
      duration="10hr" 
ENV course="aiops" \
    trainer="shivakumar" \
    duration="120hrs"      
RUN dnf install nginx -y
RUN rm -rf /usr/share/html/*
COPY index.html /usr/share/nginx/html/index.html
ADD https://github.com/AIOPS-Prudhvi/roboshop-dev-infra/blob/main/00-vpc/main.tf /tmp/
EXPOSE 80
CMD ["nginx", "-g", "deamon off;"]