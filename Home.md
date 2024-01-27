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
From the command line in the directory containing ```docker-compose.yml```, type the following in order to run the PostgreSQL Database: 
```
docker compose up
```
Then, go to ```backend``` and type:
```
go run .
```
Now you can send HTTP-Requests to the database. If you are using VSCode, we recommend extensions such as <a href="https://www.thunderclient.com/">Thunder Client</a>

## Test
To run all tests, type:
```
go test -v ./tests
```

## Static Code Analysis
We use <a href="https://staticcheck.dev/docs/">Staticcheck</a> as tool for static code analysis.

If you want to manually run the static code analysis for all packages, type: 
```
staticcheck ./...
```

You can also run it for a single package with:
```
staticcheck .
```

# Frontend
To install missing dependencies, run:
```
yarn
```

To start the development server for the Web-App, go to ```frontend/treasure-trove/``` and run:
```
yarn run dev
```