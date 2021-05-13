> [Wiki Home](https://github.com/droppyjs/droppy/wiki) / [Installation Guides](https://github.com/droppyjs/droppy/wiki/Installation-Guides) / **Caddy** 
***

This guide is for how you can setup **droppy** with Caddy, a popular open source security-focused web server that can also be used as a reverse proxy. For this use case, we're setting up Caddy to work with a reverse proxy.

# Configuration 

The configuration for your Caddyfile is fairly simple, see this example:

```caddyfile
droppy.example.com {
  proxy / 127.0.0.1:8989 {
    websocket
    transparent
  }
  timeouts none
}
```

Should you run on a different port, be sure to change `8989` to something else. 