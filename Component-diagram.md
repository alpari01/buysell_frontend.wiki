![Снимок_экрана_2022-11-19_в_19.20.06](uploads/5aedba2f7403c037dc4ad07658432d97/Снимок_экрана_2022-11-19_в_19.20.06.png)

- **Gitlab-ci** builds a jar file of **backend** with maven and runs it in a docker image using docker-compose.
- **Gitlab-ci** copies files of **frontend** and runs it in a docker image using docker-compose.
- **Nginx** is used to serve frontend files and redirect end-users to correct endpoints.
- **Backend** is connected to **frontend** on using **nginx** reverse proxy.
- Database **PostgreSQL** is used in a separate docker image.
