FROM almalinux:9
LABEL author="prudhvi" \
      course="docker" \
      duration="10hr"
ENV course="aiops" \
    trainer="shivakumar" \
    duration="120hrs"
RUN dnf install -y nginx && dnf clean all
RUN rm -rf /usr/share/nginx/html/*
COPY index.html /usr/share/nginx/html/index.html
ADD https://raw.githubusercontent.com/AIOPS-Prudhvi/roboshop-dev-infra/main/00-vpc/main.tf /tmp/main.tf
EXPOSE 80
RUN sleep 30
CMD ["nginx", "-g", "daemon off;"]