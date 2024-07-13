# Backend 

### Go Installation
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

### Start Database
From the command line in the directory containing ```docker-compose.yml```, type the following in order to run the PostgreSQL Database: 
```
docker compose up
```
Then, go to ```backend``` and type:
```
go run .
```
Now you can send HTTP-Requests to the database. In order to send HTTP-Requests, we recommend using tools such as [Postman](https://www.postman.com/) or [Thunder Client](https://www.thunderclient.com/)

### Test
To run all tests, run
```
go test -v ./test
```

### Lint
We use [Staticcheck](https://staticcheck.io/docs/). It will print any issues it finds, or nothing at all if your code is clean.

If you want to manually run the static code analysis for all packages, run
```
staticcheck ./...
```

You can also run it for a single package with:
```
staticcheck .
```

# Frontend

### Install/Update Dependencies

To install or update your dependencies, run
```
yarn install
```

### Start Development Server
To start the development server for the Web-App, go to ```frontend/treasure-trove/``` and run
```
yarn run dev
```

### Format 
We use [Prettier](https://prettier.io/) for formatting: 
```
yarn prettier . --write --tab-width 4
```

### Lint

We use [EsLint]() for linting:
```
yarn run eslint .
```