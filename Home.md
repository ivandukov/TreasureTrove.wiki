# Project Setup

## Installing Go
Check, if you have installed go:
```
go version
```

If not, use the following commands:
```
$ wget https://go.dev/dl/go1.20.4.linux-amd64.tar.gz
$ tar -C /usr/local -xzf go1.20.4.linux-amd64.tar.gz
$ sudo tar -C /usr/local -xzf go1.20.4.linux-amd64.tar.gz
$ cd ~
```

Open ```.bashrc``` and add the following lines to the end of the file:
```bash
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH
```

# Backend

# Frontend
To start the development server for the Web-App, go to ```frontend/treasure-trove/``` and run:
```
yarn run dev
```