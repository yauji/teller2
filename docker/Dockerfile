FROM python:3.6
ENV PYTHONUNBUFFERED=1

# Bullseye has been archived. The full Python image already has the build tools.
RUN printf '%s\n' \
       'deb https://archive.debian.org/debian bullseye main' \
       'deb https://archive.debian.org/debian-security bullseye-security main' \
       > /etc/apt/sources.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends nginx \
    && rm -rf /var/lib/apt/lists/*
RUN mkdir /code
WORKDIR /code
ADD requirements.txt /code/
RUN pip install -r requirements.txt
RUN pip install uwsgi
RUN pip install six
#ADD . /code/
ADD teller2.tar.gz /code/

#RUN cp -r /code/teller2/* /code/

ADD uwsgi.ini /code/teller2

ADD teller2_nginx.conf /etc/nginx/conf.d/

ENV DB_PASSWORD=postgres
ENV POSTGRES_PORT_5432_TCP_ADDR=db
#ENV DB_PASSWORD=${DB_PASSWORD}
#ENV POSTGRES_PORT_5432_TCP_ADDR=${POSTGRES_PORT_5432_TCP_ADDR}
#RUN python /code/manage.py collectstatic --noinput
RUN python /code/teller2/manage.py collectstatic --noinput

COPY entrypoint.sh /
#RUN /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
