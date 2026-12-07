# wsl-docker-vw

## Prerequisites

Install WSL3 in Powershell

```
wsl.exe --install
```

Install Ubuntu 26.04 image for WSL

https://releases.ubuntu.com/26.04.1/ubuntu-26.04.1-wsl-amd64.wsl <br/>

```
wsl --install --from-file "$env:USERPROFILE\Downloads\ubuntu-26.04.1-wsl-amd64\ubuntu-26.04.1-wsl-amd64.wsl"
```


Install Docker Desktop for Windows


https://docs.docker.com/desktop/setup/install/windows-install/

<br/>
Enable WSL integration in Docker Desktop


<img width="1264" height="804" alt="{C43724CA-F31D-440C-A9A4-E4E6C3C988D4}" src="https://github.com/user-attachments/assets/306daadf-d508-4d00-a150-7500290d6e4c" />
<br/>

## Create Cloudflare API token for DNS challenge 
This is required to be able to authenticate your Cloudflare account to be able to pull LetsEncrypt certificate for use. Instructions can be found here:<br/>

https://developers.cloudflare.com/fundamentals/api/get-started/create-token/
