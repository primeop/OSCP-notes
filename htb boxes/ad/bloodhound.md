
sudo apt install docker.io && sudo apt install docker-compose
sudo usermod -aG docker $USER
curl -L https://ghst.ly/getbhce > docker-compose.yml
sudo docker-compose pull && docker-compose up