## Install

### Nginx

1. Download the code to the specified directory, such as /root/xxx (there are too many audio source files, which causes the whole project to be relatively large)

```shell
git clone https://github.com/huangxd-/chordetect.git
``` 

2. Modify the nginx configuration file (nginx.conf) and add server

```shell
    server {
        listen 7777;

        location / {
            index index.html;
            root /root/xxx/chordetect/;
        }
    }
``` 

3. Reload nginx

```shell
service nginx reload
``` 

4. Visit link http://{ip}:7777

### CloudFlare Pages

## Bluetooth MIDI device connection tutorial

### Windows

### Mac

### iOS

### Android

## Using instructional videos

