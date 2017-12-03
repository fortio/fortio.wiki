* How do I start the http server on port 80 ?
```
sudo setcap 'cap_net_bind_service=+ep' `which fortio`
fortio server --http-port 80
```

* While using the web UI, I see `Unable to save ...` errors 

If you want fortio to save you need to have the default `-data-path` exist and be writable:
```
sudo mkdir -p /var/lib/istio/fortio
sudo chmod 1777 /var/lib/istio/fortio
```

Since 0.4.2 the go get version uses the current directory for storing/reading JSON results
