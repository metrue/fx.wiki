Make sure [Docker](https://docs.docker.com/engine/installation/) installed and running on your server first. then type `fx -h` on your terminal to check out basic help.

```
$ fx -h

NAME:
   fx - make function as a service

USAGE:
   fx [global options] command [command options] [arguments...]

VERSION:
   0.2.0

COMMANDS:
     serve    start fx server on the current host
     up       deploy a function or a group of functions
     down     destroy a function or a group of functions
     list     list deployed services
     call     run a function instantly
     use      set target deploy server address, the default is localhost
     status   show fx status
     help, h  Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --help, -h     show help
   --version, -v  print the version
```

### 1. Start fx server

```
fx serve
```
It may take minutes since `fx` needs to download some basic [docker images](https://github.com/metrue/fx/tree/master/assets/dockerfiles).

### 2. Write a function

You can check out [examples](https://github.com/metrue/fx/tree/master/examples/functions) for reference. Let's write a function as an example,  it calculates the sum of two numbers then returns:

```js
module.exports = (input) => {
    return parseInt(input.a, 10) + parseInt(input.b, 10)
}
```
Then save it to a file `sum.js`.

### 3. Deploy your function as a service

```
fx up ./examples/functions/func.js
```
if everything ok, you will get an `url` for service.

### 4. Test your service

then you can test your service:
```
curl -X POST <url> -H "Content-Type: application/json" -d '{"a": 1, "b": 1}'
```