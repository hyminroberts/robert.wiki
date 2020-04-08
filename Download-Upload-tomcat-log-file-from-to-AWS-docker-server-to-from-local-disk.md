1). Connect to OpenVPN(with account zhonghui/2019-Etix!!);
2). Input Etix's Duo passcodes on your phone;
3). Identify IP of docker host at the end of build log; (After building your working branch on Jenkins succeeded)
4). Open Putty or other SSH tools, ssh to the IP you got in step #3) with the same credentials as your VPN account;
5). Use "docker -ps" to list docker(s), for your working branch, there would usually be two processes named www & boxoffice
6). Run command "docker exec -it boxoffice /bin/bash" or "docker exec -it www /bin/bash" to go into docker directory;
7). Go to tomcat logs directory "cd /usr/local/tomcat/logs" to see available log files;
8). Copy a log file from docker process to docker host(identified IP) by running "docker cp boxoffice:/usr/local/tomcat/logs/catalina.out ./";
9). Exit back to /home/etix/zhonghui to check the copied file running "dir";
10). Open command line on your Windows OS;
11). Copy files from docker host server to local computer using ssh, like the following:
pscp.exe zhonghui@10.10.1.28:/home/etix/zhonghui/catalina.out C:\usr\local\tomcat\logs
For more details on securely copying file in command-line(pscp.exe), please refer to:
[https://stackoverflow.com/questions/30553428/copying-files-from-server-to-local-computer-using-ssh](https://stackoverflow.com/questions/30553428/copying-files-from-server-to-local-computer-using-ssh)
12). Similarly, to upload local file to docker server, you just need to run
pscp.exe C:\usr\local\tomcat\logs\text.txt zhonghui@10.10.1.28:/home/etix/zhonghui/
13). Go to docker host directory /home/etix/zhonghui to check the uploaded file running "dir";
14). Copy files from host to docker container, by running command "docker cp ./test.txt boxoffice:/usr/local/tomcat/logs".
For more details on the docker copy commands, please refer to:
[https://stackoverflow.com/questions/22907231/copying-files-from-host-to-docker-container](https://stackoverflow.com/questions/22907231/copying-files-from-host-to-docker-container)