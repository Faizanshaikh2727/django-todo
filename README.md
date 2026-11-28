# Django Todo App: Docker Deployment on AWS EC2

A Django todo application containerized with Docker and deployed on an AWS EC2 instance.
Forked from [shreys7/django-todo](https://github.com/shreys7/django-todo). The DevOps part
(Dockerfile, image, Docker Hub, EC2 deployment) is my work.

## Tools
Git, GitHub, Docker, Docker Hub, AWS EC2, Linux (Amazon Linux 2023), Python

## Workflow
Code (GitHub) -> Dockerfile -> Docker image -> Docker Hub -> EC2 (pull + run) -> Public IP

## Steps
1. Forked and cloned the repo, ran the app locally in a virtual environment
2. Generated `requirements.txt` using `pip freeze`
3. Wrote a `Dockerfile` and `.dockerignore`
4. Built the image and tested the container locally
5. Tagged and pushed the image to Docker Hub
6. Launched an EC2 instance (t3.micro, Amazon Linux 2023), opened ports 22 and 8000
7. Installed Docker on EC2, pulled the image and ran the container

## Commands
```
docker build -t django-todo .
docker tag django-todo 27310607003/django-todo:latest
docker push 27310607003/django-todo:latest

# on EC2
sudo docker pull 27310607003/django-todo:latest
sudo docker run -d -p 8000:8000 27310607003/django-todo:latest
```

## Screenshots
![EC2 running](docs/screenshots/01-ec2-running.png)
![Security group](docs/screenshots/02-security-group.jpg)
![docker ps on EC2](docs/screenshots/03-docker-ps.jpg)
![App live](docs/screenshots/04-app-live.jpg)
![Docker Hub](docs/screenshots/05-docker-hub.jpg)

## Problems I faced and fixed
- `DisallowedHost` on EC2: added the host to `ALLOWED_HOSTS`, rebuilt and pushed the image
- `COPY requires at least two arguments`: Dockerfile line was missing the destination
- `tag does not exist` on push: forgot to run `docker tag` first
- Docker engine 500 error and DNS errors: restarted Docker Desktop, fixed network/DNS

## Notes
- The EC2 public IP changes when the instance is stopped and started
- `ALLOWED_HOSTS = ['*']` is for testing only
- SQLite is inside the container, so data is lost if the container is removed

## Next steps
Jenkins CI/CD pipeline, Elastic Load Balancer, RDS

Author: Mohammad Faizan Shaikh