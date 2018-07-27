# Steps

1. Fetch `InfuraOfficeJava.jar` file of InfuraOfficeJava project. You can download one from [Release](https://github.com/sinri/InfuraOfficeJava/releases), or you may build and package one by yourself.
1. If you want to customize your running configuration, prepare a config file.
1. Ensure a runtime directory, which must be writable for the user who would run InfuraOfficeJava program.
1. Now, run `java -jar InfuraOfficeJava.jar [/path/to/config]`. Note, the path of config file is optional.

# Sample Config File

```json
{
  "minLogLevel":"INFO",
  "privateKeyPath":"~/.ssh/id_rsa",
  "httpListenPort":8080,
  "remoteAgentMaxWorker":3,
  "runtimeDir":"/opt/InfuraOfficeJava/runtime"
}
```

* `minLogLevel`: one of `DEBUG`, `INFO`, `WARN`, `ERROR`.
* `privateKeyPath`: the path of private key used for SSH2
* `httpListenPort`: HTTP Server Port
* `remoteAgentMaxWorker`: the number of the threads in thread pool of remote workers
* `runtimeDir`: a writable directory to store data
