fastapi-nginx-docker-template

- Template to deploy Fastapi applications to Production

- Run only FastAPI application

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn src.server.main:app --host 0.0.0.0 --port 8080
```

- Run using Docker compose 
```bash 
docker compose -f docker-compose.yml up -d
```

- Test Application
```bash
curl http://localhost:8080/greet
```

- Expected Response
    - {"message":"Welcome to FastAPI!"}


- Build docker image
```bash
docker build -t dwani/fastapi-nginx-docker-template -f Dockerfile . 
```

- Verify syntax for nginx
```bash
docker run --rm dwani/fastapi-nginx-docker-template nginx -t -c /etc/nginx/nginx.conf
```

- Expected Response
```bash
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```