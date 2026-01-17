# Install-Lyrion-Media-Server-LMS-with-waveinput-on-Synology-DSM-7.x

## Prerequisites
- Synology with installed sound drivers (https://github.com/bthamburg/DSM-7.x-compile-sound-kernel-modules)
- SSH activated on Synology and knowledge about the use
- Path to the sound device. For me: /dev/snd
- Path to your music. For me: /volume1/Audio \(I use it in readonly)

>[!TIP]
>If you have allready installed LMS get your current docker configuration with lavie/runlike: [**lavie**](https://github.com/lavie/runlike)
> ```bash
>sudo docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
>    assaflavie/runlike YOUR-LMS-CONTAINER-NAME
>```

Important is: **--volume \<folder>:/config** \
Adjust the commands in the next steps.

## STEP 1: Folders
For me I have a folder for all my docker containers created in the Control Panel->Shared folder: /volume1/docker. 

> /config for configuration \
> /playlist for the playlist files

```bash
mkdir /volume1/docker/lms
mkdir /volume1/docker/lms/config
mkdir /volume1/docker/lms/playlist
```

## STEP 2: Custom config script

For the first start and after each update of the container the permissions of the sound device must be reset and the alsa-utils must be reinstalled.

>/volume1/docker/lms/config/custom-init.sh
```bash
apt-get update -qq
apt-get install --no-install-recommends -qy alsa-utils
chmod -fR 777 /dev/snd
if test -f /config/asound.state; then
  alsactl --file /config/asound.state restore
fi
```

## STEP 3: Create and start LMS

Get you UID and GIP in ssh bash:
```bash
id
```
You get something like this:
>uid=**1026**(username) gid=**100**(users)


```bash
sudo docker run -it --name=LMS \
                    --hostname=LMS \
                    --device /dev/snd \
					--volume /volume1/docker/lms/config:/config \
					--volume /volume1/Audio:/music:ro \
					--volume /volume1/docker/lms/playlist:/playlist \
					-e LANG=de_DE.UTF-8\
					-e LANGUAGE=de_DE.UTF-8 \
					-e PUID=1026 \
					-e GUIP=100 \
					--network=host \
					--workdir=/config \
					--restart=always \
					--detach=true \
					-t lmscommunity/lyrionmusicserver:dev
```

>[!TIP]
> For more information see: 
> (https://hub.docker.com/r/lmscommunity/lyrionmusicserver) or (https://lyrion.org/getting-started/beginners-guide-synology-docker/)

## STEP 4: Adjust volume and save mixerconfig

```bash
sudo docker exec -it LMS /bin/bash
root@LMS: alsamixer
root@LMS: alsactl --file /config/asound.state store
```
>[!TIP]
>if you use exit the container stops. Use \<CRTL>+\<P>+\<Q> insted.
