# Part 1

1: sudo docker run -d --name alpine_sleeper alpine sleep 1000


2: sudo docker ps


3: sudo docker stop alpine_sleeper


4: sudo docker rm alpine_sleeper


5: sudo docker rmi alpine

# Part 2

1: sudo docker run -d --name ubuntu-server ubuntu sleep 1000


2: sudo docker exec -it ubuntu-server bin/sh


3: apt update


4: apt install curl


5: sh -c 'while true; do echo "Input website:"; read website; echo "Searching.."; sleep 1; curl http://$website; done'


6: helsinki.fi
