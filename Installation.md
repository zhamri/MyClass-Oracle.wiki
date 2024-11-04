```
sudo docker pull container-registry.oracle.com/database/free:latest

sudo docker run -d --name oracle-free \
    -p 1521:1521 -p 5500:5500 \
    -e ORACLE_PASSWORD=abc123 \
    container-registry.oracle.com/database/free:latest
```