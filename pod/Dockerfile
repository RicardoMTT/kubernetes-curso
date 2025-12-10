FROM ubuntu

RUN apt-get update

ENV TZ=America/New_York

RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

RUN apt-get install -y nginx

RUN echo "Hello World" > /var/www/html/index.html

ENTRYPOINT [ "/usr/sbin/nginx","-g","daemon off;" ]

EXPOSE 80