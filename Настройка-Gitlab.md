1.  Gitlab Runner deployment:
На сервере, где работает Gitlab CI выполните команду:

docker run -d --name gitlab-runner --restart always \
-v /srv/gitlab-runner/config:/etc/gitlab-runner \
-v /var/run/docker.sock:/var/run/docker.sock \
gitlab/gitlab-runner:latest

После запуска Runner нужно зарегистрировать, это можно сделать командой:

```sserdj7@gitlab-storybook:~$ sudo docker exec -it gitlab-runner gitlab-runner register --run-untagged --locked=false
Runtime platform                                    arch=amd64 os=linux pid=13 revision=003fe500 version=12.7.1
Running in system-mode.                            
                                                   
Please enter the gitlab-ci coordinator URL (e.g. https://gitlab.com/):
https://gitlab.moremam.ru
Please enter the gitlab-ci token for this runner:
BpeRXAcBPGbNdhxzqij2
Please enter the gitlab-ci description for this runner:
[2a4ffeeee8af]: storybook-runner
Please enter the gitlab-ci tags for this runner (comma separated):
linux,xenial,ubuntu,docker
Registering runner... succeeded                     runner=BpeRXAcB
Please enter the executor: ssh, virtualbox, docker-ssh+machine, kubernetes, custom, docker-ssh, shell, docker, parallels, docker+machine:
docker
Please enter the default Docker image (e.g. ruby:2.6):
alpine:latest
Runner registered successfully. Feel free to start it, but if it's running already the config should be automatically reloaded! 
sserdj7@gitlab-storybook:~$ C
```

2.  Creating Gitlab registry using this article:

 https://dev.to/zaptic/how-to-gitlab-and-docker-registry-2moh

https://docs.gitlab.com/ce/administration/packages/container_registry.html

3.  Create bridge network for docker-container: - **No Success**

> docker network create gitlab-registry --driver bridge

4. Check certificate on docker container gitlab-ce via openssl and nmap:

```  
root@gitlab:/# openssl s_client -showcerts -servername gitlab.moremam.ru -connect gitlab.moremam.ru:443 > cacert.pem
depth=2 C = IE, O = Baltimore, OU = CyberTrust, CN = Baltimore CyberTrust Root
verify return:1
depth=1 C = US, ST = CA, L = San Francisco, O = "CloudFlare, Inc.", CN = CloudFlare Inc ECC CA-2
verify return:1
depth=0 C = US, ST = CA, L = San Francisco, O = "Cloudflare, Inc.", CN = sni.cloudflaressl.com
verify return:1
 
root@gitlab:/# nmap --script ssl-enum-ciphers -p 443 gitlab.moremam.ru

Starting Nmap 7.01 ( https://nmap.org ) at 2020-01-25 13:32 UTC
Nmap scan report for gitlab.moremam.ru (104.18.49.166)
Host is up (0.0061s latency).
Other addresses for gitlab.moremam.ru (not scanned): 104.18.48.166 2606:4700:3033::6812:30a6 2606:4700:3036::6812:31a6
PORT    STATE SERVICE
443/tcp open  https
| ssl-enum-ciphers: 
|   TLSv1.0: 
|     ciphers: 
|       TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA (secp256r1) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA (secp256r1) - A
|     compressors: 
|       NULL
|     cipher preference: server
|   TLSv1.1: 
|     ciphers: 
|       TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA (secp256r1) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA (secp256r1) - A
|     compressors: 
|       NULL
|     cipher preference: server
|   TLSv1.2: 
|     ciphers: 
|       TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256 (secp256r1) - A
|       TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256 (secp256r1) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA (secp256r1) - A
|       TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256 (secp256r1) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 (secp256r1) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA (secp256r1) - A
|       TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384 (secp256r1) - A
|     compressors: 
|       NULL
|     cipher preference: server
|_  least strength: A

Nmap done: 1 IP address (1 host up) scanned in 1.94 seconds ```

5.  Так и не удалось залогиниться в docker registry: docker login gitlab.moremam.ru:4567
``` root@gitlab-storybook:/srv/gitlab# docker login gitlab.moremam.ru:4567
Username: sergeykacmd
Password: 
Error response from daemon: Get https://gitlab.moremam.ru:4567/v2/: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)```

6.  CI/CD Pipeline prepare - **In progress**

7.  Нужно написать тесты