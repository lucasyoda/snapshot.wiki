version: '3'

services:
  polkadot:
    container_name: polkadot
    image: parity/polkadot:latest
    ports:
      - 30321:30333 # p2p port
      - 9911:9933 # rpc port
      - 9921:9944 # ws port
    command: [
      "--name", "YourNOdeName",
      "--rpc-cors", "all",
      "--pruning", "1000",
      "--chain", "polkadot",
      "--unsafe-pruning",
      "--validator",
      "--telemetry-url", "wss://telemetry.polkadot.io/submit/ 1",
      "--unsafe-rpc-external"
    ]
    deploy:
      resources:
        limits:
          memory: 5120m
        reservations:
          memory: 2048m
    volumes:
      - /data/polkadot:/polkadot
    networks:
      validators:
        ipv4_address: 172.100.6.11


  webserver:
    container_name: webserver
    image: nginx:latest
    ports:
      - 80:80
      - 443:443
    restart: always
    volumes:
      - /etc/nginx/conf/:/etc/nginx/conf.d/:ro
      - /etc/certbot/www:/var/www/certbot/:ro
      - /etc/www/certbot/conf/:/etc/nginx/ssl/:ro
      - /etc/www/html/:/var/www/html:ro
  certbot:
    image: certbot/certbot:latest
    volumes:
      - ./certbot/www/:/var/www/certbot/:rw
      - ./certbot/conf/:/etc/letsencrypt/:rw
      #- certbot_challenges:/var/www/.well-known/acme-challenge


networks:
  validators:
     driver: bridge
     ipam:
       config:
        - subnet: 172.100.6.0/24
          gateway: 172.100.6.1