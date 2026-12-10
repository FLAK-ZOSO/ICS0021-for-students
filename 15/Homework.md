# Linux Administration - Week 15 - Practice session

## Services

### Web server

We set up together Nginx to [serve static content](https://docs.nginx.com/nginx/admin-guide/web-server/serving-static-content/), just some HTML page.

### Containers

We choose some small cute containerized Web application and...

- we pull the image
- we build it
- we start it
- we stop it
- we remove it
- we purge the resources

### Reverse proxy

We start the application from the previous exercise, then we configure Nginx to serve it on port 80.

HedgeDoc must be served on port 80 with HTTP at path `/hedgedoc/`.
Its port 3000 must only be reachable locally by Nginx.
