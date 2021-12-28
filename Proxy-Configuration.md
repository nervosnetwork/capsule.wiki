Note, here we assume you have proxy on 127.0.0.1:7070 (localhost, socks5). 

### MacOS
Put the following configuration in `.docker/config.json`:
```json
{
  "proxies" : {
    "default" : {
      "httpsProxy" : "socks5h://host.docker.internal:7070",
      "httpProxy" : "socks5h://host.docker.internal:7070",
      "noProxy" : "192.168.0.1/16,127.0.0.0/8"
    }
  }
}
```
The `host.docker.internal` is the host ip address (127.0.0.1, host) inside docker. 

### Linux
On linux, we can't use `host.docker.internal` any more. The following might work:
```
{
  "proxies" : {
    "default" : {
      "httpsProxy" : "socks5h://172.17.0.1:7070",
      "httpProxy" : "socks5h://172.17.0.1:7070",
      "noProxy": "192.168.0.1/16,127.0.0.0/8"
    }
  }
}
```
If it doesn't work, try googling to find out the host ip address inside docker.


### Option `--host`
After version [0.7.2](https://github.com/nervosnetwork/capsule/releases/tag/v0.7.2), docker in capsule can work in 'host' mode. You can use '127.0.0.1` directly in docker container. See more in [Use host networking](https://docs.docker.com/network/host/)
