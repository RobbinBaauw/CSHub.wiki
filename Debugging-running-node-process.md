1. SSH to VM, then `docker exec -it cshub-server sh` to connect to container
2. `ps`, get node process id, run `kill -usr1 $id$` (replace $id$ by the actual id)
3. Create a reverse tunnel from the docker container to the VM: `ssh -R9229:localhost:9229 user@172.17.0.1` (172.17.0.1 is ip of docker host vm, 9229 is node debug port). If ssh is not installed, `apk add openssh-client`
4. Tunnel from your own machine to VM: `ssh -L1000:localhost:9229 user@vmhost -p 22` and in your chrome://inspect, add localhost:1000

Enjoy :)