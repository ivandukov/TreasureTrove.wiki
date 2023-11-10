# Preperations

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
Go to ```frontend/treasure-trove/``` and type:
```
yarn run dev
```