#### How do I start the http server on port 80?
```
sudo setcap 'cap_net_bind_service=+ep' `which fortio`
fortio server --http-port 80
```

#### How is Fortio different from [wrk](https://github.com/wg/wrk)?

  - Fortio can run at fixed QPS, not just "max". The most meaningful latency data comparison is typically done at a set load, as opposed to "as fast as possible". `fortio -qps 1000` will run at 1k requests per second for instance.

  - Fortio can run for an exact number of calls (useful for functional metrics test), for a duration, 
or until interrupted.

  - Fortio is not only a load generation tool but also a server, that let's you test proxies, ingresses and other system while keeping the dependencies minimal and reliable

  - Fortio can generate grpc load in addition to optimized http1.1; and standard go tls and http2.

  - Fortio is also a go library, you can integrate it easily in your go code/tests, [see this example](https://github.com/istio/istio/blob/0.3.0/tests/e2e/tests/mixer/mixer_test.go#L496-L506). It doesn't have any dependencies beside go itself and grpc (for the optional grpc tests)

  - Fortio's includes powerful and battle tested [stats and histogram code](https://github.com/istio/fortio/blob/master/stats/stats.go) 

  - Fortio's integrates a simple yet powerful web UI to trigger test and graph and compare results (uses [Chart.js](https://github.com/chartjs/Chart.js))

#### How is it different from [httpbin](https://github.com/kennethreitz/httpbin)?

  - Fortio server side is not as powerful and varied as httpbin in general as it is meant as a load and performance testing client and server, not a general http protocol server.

  - As mentioned in the [previous question](https://github.com/istio/fortio/wiki/FAQ#how-is-fortio-different-from-wrk), Fortio contains a client generation and simple yet powerful web UI to trigger test and graph and compare results

  - Fortio can generate probabilistically programmed http return codes e.g "status=503:0.5,429:1.5" will return ~ 98% of normal 200 success and 0.5% of 503 and 1.5% of 429 simulated http error codes.

  - Fortio can delay responses to it's default echo handler to any go duration, and since 0.6.0, with percentage of distribution as well, e.g. "delay=250us" or "delay=1ms:10%,7ms:1%"

  - Those 2 features above can be combined in a single request.

  - Fortio has a handy text/human readable /debug endpoint echoing back all the request and more.

#### While using the web UI, I see `Unable to save ...` errors 

  If you want fortio to save you need to have the default `-data-path` exist and be writable:
  ```
  sudo mkdir -p /var/lib/istio/fortio
  sudo chmod 1777 /var/lib/istio/fortio
  ```

  Since 0.4.2 the go get version uses the current directory for storing/reading JSON results

#### How do I get started contributing to fortio?

  Fortio is written in Go (plus some html5 and javascript for the optional UI) so you first
  need to [Install go](https://golang.org/doc/install) (golang 1.8 or later)

  Fortio uses a short [vanity](https://golang.org/cmd/go/#hdr-Remote_import_paths) package URLs (istio.io/fortio) - so when you fork https://github.com/istio/fortio (click the upper right 'Fork' button, and 'Star' it too while you are at it ;-) ) you need to place
  your fork in `~/go/src/istio.io/fortio` (like it happens automatically when you do `go get istio.io/fortio`)

  From there you should be able to `go install .` and run `fortio` (you need to put ~/go/bin in your PATH).
  Don't forget to test and follow the
  other steps in the Readme [Contributing](https://github.com/istio/fortio/blob/master/README.md#contributing)
  section

#### I ran `make webtest` and it failed...

If you see something like
```
Error parsing reference: "istio/fortio.build:v5 as build" is not a valid repository/tag
```
it means your docker version is too old to understand [multistage builds](https://docs.docker.com/develop/develop-images/multistage-build/). Please [upgrade](https://www.docker.com/community-edition#/download) to docker CE 17.05 or newer. 