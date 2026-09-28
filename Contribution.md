# How to rebuild it

I've worked on Debian system, but i'm conscious that this software will be used by noobs.
So, if you want to rebuild Windows executable from water_pump script, following that process.

Make sure you are in `su` :
```
su
```

## Install docker
```
apt update
apt install docker.io -y
```

## Pull repository
```
git clone https://github.com/bastoon577-lang/websocket-client.git
cd websocket-client/
```

## Build it in docker
```
docker run --rm -v "$(pwd):/src" cdrx/pyinstaller-windows \
"pip install websockets; \
 pyinstaller --clean --onefile --noconsole \
 --hidden-import=websockets \
 --hidden-import=websockets.legacy \
 --hidden-import=websockets.legacy.client \
 --hidden-import=websockets.client \
 --hidden-import=websockets.imports \
 websocket-client.py"
```

## Extract Windows executable

You will look for windows executable in `/dist`, so extract it in `root` before pushing on repository :
```
cp dist/websocket-client.exe .
```

#### Auteur : *Sébastien DALIGAULT*. 
