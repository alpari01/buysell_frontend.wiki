
![image](https://user-images.githubusercontent.com/91744404/222806001-582e6ab6-a805-4602-9daf-83b8e1910228.png)

- **Gitlab-ci** builds a jar file of **backend** with maven and runs it in a docker image using docker-compose.
- **Gitlab-ci** copies files of **frontend** and runs it in a docker image using docker-compose.
- **Nginx** is used to serve frontend files and redirect end-users to correct endpoints.
- **Backend** is connected to **frontend** on using **nginx** reverse proxy.
- Database **PostgreSQL** is used in a separate docker image.
