points of configuration to enable HTTPS for client traffic

1. In `nginx.conf` on http server, for listener configuration:
```
        listen 443 ssl;
        ssl_certificate       /usr/local/nginx/conf/site.pem;
        ssl_certificate_key   /usr/local/nginx/conf/site.pem;
```
2. In `nginx.conf` on http server, for keycloak backend, enable this property
```
proxy_set_header X-Real-IP $remote_addr; # in an https configuration, there is a native nginx which will do this j
ob, so the X-Real-IP header will be already set.
```
3. In `orthanc.json` configuration, under `Keycloak`, ensure the Url value matches the server name and protocol. For example:
```
"Url": "https://orthweb.digihunch.com/keycloak/"
```
4. In `docker-compose.yaml`, make sure nginx service opens port 443 instead of 80, and the certificate are mounted
```
#    ports: ["443:443"]
#    volumes:
#      - /.../crt.pem:/etc/nginx/tls/crt.pem
#      - /.../key.pem:/etc/nginx/tls/key.pem
```
5. In `docker-compose.yaml`, make sure keycloak service has the following two environment variables configured correctly:
```
      KC_HOSTNAME_URL: "https://orthweb.digihunch.com/keycloak"
      KC_HOSTNAME_ADMIN_URL: "https://orthweb.digihunch.com/keycloak"
```
6. If image sharing workflow is configured, also change the following environment variables for authorization service:
```
      PUBLIC_ORTHANC_ROOT: "https://orthweb.digihunch.com/orthanc/"
      PUBLIC_LANDING_ROOT: "https://orthweb.digihunch.com/orthanc/ui/app/token-landing.html"
```