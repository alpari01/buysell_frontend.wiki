# Dependencies

### Install Docker

```
# Update system 
sudo apt-get update

# Install docker 
sudo apt install docker.io

# Enable service
sudo systemctl enable --now docker

# Confirm installation 
docker --version
```

### Install NGINX

```
sudo apt install nginx
```

### Install Gitlab Runner

```
# Download the binary for your 
system sudo curl -L --output /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-amd64  

# Give it permission to execute 
sudo chmod +x /usr/local/bin/gitlab-runner  

# Create a GitLab Runner user 
sudo useradd --comment 'GitLab Runner' --create-home gitlab-runner --shell /bin/bash  

# Install and run as a service 
sudo gitlab-runner install --user=gitlab-runner --working-directory=/home/gitlab-runner 
sudo gitlab-runner start

# Give it permission to run docker with sudo privileges
sudo usermod -a -G sudo gitlab-runner
```

### Install Java 17

```
apt install openjdk-17-jdk openjdk-17-jre
```

---

# Backend setup

### Setup gitlab runner

- Use `gitlab-runner register`
- Enter gitlab-ci coordinator URL `https://gitlab.cs.ttu.ee/`
- Enter gitlab-ci token `GR1348941j48XgmVpYc7LzaU7PSgC`
- Enter description `backend runner`
- Enter tags `main`
- Enter executor `shell`

### Setup backend docker-compose

- Create docker-compose.yml file in separate folder

```
version: "3.7"
services:
        web-project:
                image: web-project:latest
                container_name: web-project
                restart: always
                ports:
                        - 8080:8080
                volumes:
                        - /${path}/application.properties:/app/application.properties
```

### Setup backend properties

- Create application.properties file in the same folder

```
spring.datasource.url=jdbc:postgresql://${ip_address}:${port}/postgres
spring.datasource.username=${username}
spring.datasource.password=${password}
spring.datasource.driver-class-name=org.postgresql.Driver
spring.liquibase.change-log= classpath:/db/changelog/changelog-master.xml
```

### Setup postgreSQL docker-compose

- Create docker-compose.yml file in separate folder

```
version: "3.7"		
services:
        postgres:
                image: postgres:14.1
                environment:
                        - POSTGRES_USER=${username}
                        - POSTGRES_PASSWORD=${password}
                ports:
                        - '5432:5432'
                volumes:
                        - ./postgres-data:/var/lib/postgresql/data
```

- Start it with `docker-compose up -d`

---

# Frontend setup

### Setup gitlab runner

- Use `gitlab-runner register`
- Enter gitlab-ci coordinator URL `https://gitlab.cs.ttu.ee/`
- Enter gitlab-ci token `GR13489417p74wYM-_DJDWAiBi8ma`
- Enter description `frontend runner`
- Enter tags `main`
- Enter executor `shell`

### Setup docker-compose

- Create docker-compose.yml file in separate folder

```
version: "3.7"
services:
        web-project:
                image: vue:latest
                container_name: vue
                restart: always
                ports:
                        - 8081:8080
```

### Setup nginx

- Go to file `/etc/nginx/sites-enabled/default`
- Comment line 

```
listen \[::\]:80 default_server;
```

- Add following parameters to server block

```
server {

	...

	location /api {
		proxy_pass http://localhost:8080/api;
	}

	location / {
		proxy_pass http://localhost:8081;
	}
}
```