to start I made a docker-compose.yaml file in /opt/nginx/ and I put the following code into the YAML file which worked for me
docker compose file with web and database:
``Version: 3.1``
``services:``
  ``webserver:``
    ``image: nginx:latest``
    ``container_name: webserver``
    ``ports:``
      ``- 9090:80``
    ``volumes``
      ``- /var/www/html``
`    restart: always`
`db:`
  `image: mariadb: 10.0.6.4-focal`
  `volumes:___________`
    `-db_data:/var/lib/mysql`
  `restart: always`
  `environment:`
    `- MYSQL_ROOT_PASSSWORD=`
    `- MYSQL_DATABASE=nginx`
    `- MYSQL_USER-user`
    `- MYSQL_PASSWORD=`
  `expose:`
    `- 3306`
    `- 33060`
`volumes:`
     `db_data:`

This pafter writing the code for the file, while in the same directory I ran "sudo docker up -d" to run the docker compose and then I ran sudo docker ps to make sure that it was running and what port it was running on. After I made sure docker was running, I went on the mgmt01 box and connected to the docker  webpage through the web browser by searching "docker01-michael:9090" which took me to my nginx webpage