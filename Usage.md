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

Here is step by step to make your first function into a service.

* start server

```
fx serve
```

now you can make a function to a service in a second.

```
fx up ./examples/functions/func.js
```

the function defined in *examples/functions/func.js* is quite simple, it calculates the sum of two numbers then returns:
```js
module.exports = (input) => {
    return parseInt(input.a, 10) + parseInt(input.b, 10)
}
```

then you can test your service:
```
curl -X POST <service url> -H "Content-Type: application/json" -d '{"a": 1, "b": 1}'
```

of course you can do more.

```
Usage:
$ fx serve                                      start f(x) server
$ fx up   func1.js func2.py func3.go ...        deploy a function or a group of functions
$ fx down [service ID] ...                      destroy a function or a group of functions
$ fx list                                       list deployed services
$ fx --version                                  show current version of f(x)
```

#### How to write your function

functions example with Node, Ruby, Python, PHP, Go, Java, Julia.

* Node/JavaScript
```js
module.exports = (input) => {
    return parseInt(input.a, 10) + parseInt(input.b, 10)
}
```


* Ruby
```ruby
def fx(input)
    return input['a'] + input['b']
end
```

* Python
```py
def fx(input):
    return input['a'] + input['b']
```

* PHP
```php
<?php
    function Fx($input) {
        return $input["a"]+$input["b"];
    }
```

* Go
```go
package main

type Input struct {
	A int32
	B int32
}

type Output struct {
	Sum int32
}

func Fx(input *Input) (output *Output) {
	output = &Output{
		Sum: input.A + input.B,
	}
	return
}
```

* Java
```java
package fx;

import org.json.JSONObject;

public class Fx {
    public int handle(JSONObject input) {
        String a = input.get("a").toString();
        String b = input.get("b").toString();
        return Integer.parseInt(a) + Integer.parseInt(b);
    }
}
```

* Julia
```julia
struct Input
    a::Number
    b::Number
end

fx = function(input::Input)
    return input.a + input.b
end
```