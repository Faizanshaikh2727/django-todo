Django Todo App: Docker + Jenkins CI/CD on AWS EC2

A Django todo application containerized with Docker, deployed on an AWS EC2 instance, and automated with a Jenkins CI/CD pipeline.
Forked from shreys7/django-todo. The DevOps part
(Dockerfile, image, Docker Hub, EC2 deployment, Jenkins pipeline) is my work.

Tools

Git, GitHub, Docker, Docker Hub, Jenkins, AWS EC2, Linux (Amazon Linux 2023), Python

Workflow

Code (GitHub) -> Jenkins -> Docker image -> Docker Hub -> EC2 (run container) -> Public IP

Jenkins pipeline stages: Checkout -> Build -> Push -> Deploy

Steps

1. Forked and cloned the repo, ran the app locally in a virtual environment
2. Generated requirements.txt using pip freeze
3. Wrote a Dockerfile and .dockerignore
4. Built the image and tested the container locally
5. Tagged and pushed the image to Docker Hub
6. Launched an EC2 instance (Amazon Linux 2023), opened ports 22, 8000 and 8080
7. Installed Docker on EC2, pulled the image and ran the container
8. Installed Java 21 and Jenkins on EC2, gave the jenkins user Docker access
9. Saved the Docker Hub access token in Jenkins Credentials (ID: dockerhub-creds), never in the repo
10. Wrote a jenkinsfile and created a Jenkins Pipeline job (Pipeline script from SCM, branch develop)
11. Ran the pipeline: Jenkins pulled the code from GitHub, built the image, pushed it to Docker Hub and deployed the container on EC2

Commands

docker build -t django-todo .
docker tag django-todo 27310607003/django-todo:latest
docker push 27310607003/django-todo:latest

# on EC2
sudo docker pull 27310607003/django-todo:latest
sudo docker run -d -p 8000:8000 27310607003/django-todo:latest

# Jenkins setup on EC2
sudo dnf install -y java-21-amazon-corretto
sudo dnf install -y jenkins
sudo systemctl enable --now jenkins
sudo usermod -aG docker jenkins

Jenkins pipeline

The jenkinsfile in this repo defines the pipeline:

Stage
What it does
Checkout
Pulls the latest code from GitHub
Build
Builds the Docker image, tagged latest and with the build number
Push
Logs in to Docker Hub using Jenkins Credentials and pushes both tags
Deploy
Stops the old container and runs the new one on port 8000

Build #4 passed. The Docker Hub repository shows the latest and 4 tags pushed by Jenkins.

Screenshots

�
�
�
�
�

EC2 running
Security group
docker ps on EC2
App live
Docker Hub

Problems I faced and fixed

• DisallowedHost on EC2: added the host to ALLOWED_HOSTS, rebuilt and pushed the image
• COPY requires at least two arguments: Dockerfile line was missing the destination
• tag does not exist on push: forgot to run docker tag first
• Docker engine 500 error and DNS errors: restarted Docker Desktop, fixed network/DNS
• Jenkins failed to start with failed to find a valid Java installation: installed java-21-amazon-corretto
• Jenkins Built-In Node went offline (Disk space is below threshold of 1.00 GiB on /tmp): lowered the Free Temp Space Threshold to 500MiB and brought the node back online
• Build failed with No flow definition, cannot run: the job had no Pipeline definition saved, so I set it to Pipeline script from SCM
• Build failed with Unable to find Jenkinsfile: the file name is case-sensitive, so I set the Script Path to match the repo file name (jenkinsfile)
• Forgot the Jenkins admin password: temporarily turned security off in config.xml, created a new admin user, and turned security back on

Notes

• The EC2 public IP changes when the instance is stopped and started
• ALLOWED_HOSTS = ['*'] is for testing only
• SQLite is inside the container, so data is lost if the container is removed
• The Docker Hub token lives only in Jenkins Credentials, not in this repo
• Jenkins runs on port 8080, which should be restricted to my own IP in the Security Group

Next steps

GitHub webhook (auto build on push), Elastic IP, Elastic Load Balancer, RDS, Nexus
Webhook test
Auto Build test.

Author: Mohammad Faizan Shaikh
