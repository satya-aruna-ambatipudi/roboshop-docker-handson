FROM python:3.14
WORKDIR /app
EXPOSE 8080
COPY *.py .
COPY requirements.txt .
CMD ["/app/gunicorn","--config","gunicorn.conf.py","--no-control-socket","payment:app"]