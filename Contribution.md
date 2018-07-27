fx use [Project](https://github.com/metrue/fx/projects) to manage the development.

### Local Development 

* Environment Requirements

1. Docker: make sure [Docker](https://docs.docker.com/engine/installation/) installed and running on your server.
2. dep: fx project uses [dep](https://github.com/golang/dep) to do the golang dependency management.
3. protoc/grpc: Used for RPC and types definition (See a [setup script (https://gist.github.com/muka/4cc42c478b2699f0969450a1ec1ce44c) example)


* Build & Test

```
$ git clone https://github.com/metrue/fx
$ cd fx && make install-deps
```

Then you can build and test:

```
$ make build
$ ./build/fx -h
```

* Open Pull Request

Wellcome.