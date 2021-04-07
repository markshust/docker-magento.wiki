**The next varnish image was used:**
[eeacms/varnish](https://hub.docker.com/r/eeacms/varnish/)

But it has only varnish 4.0 version.

This image has VAC (varnish admin console).

General VAC url -> http://localhost:6085/

basic auth (from dockec-compose.yml)-> admin:admin

GUI url -> http://localhost:6085/html
![https://i.ibb.co/zNH0GQ2/vac-gui.png](https://i.ibb.co/zNH0GQ2/vac-gui.png)
**Another image can be used as well:**

ghcr.io/emgag/varnish:6.6.0

[emgag/varnish](https://hub.docker.com/r/emgag/varnish/)

[github.com/emgag/docker-varnish](https://github.com/emgag/docker-varnish)

emgag/varnish has varnish 6, but it has no VAC.

**Configuration:**

The main magic is in default.conf file - so varnish is a reverse proxy

location / {

    proxy_pass http://varnish:6081;

    proxy_set_header X-Real-IP  $remote_addr;

    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    proxy_set_header X-Forwarded-Proto https;

    proxy_set_header X-Forwarded-Port 8443;

    proxy_set_header Host $host;

    proxy_buffer_size   128k; #need to increase varnish buffer size

    proxy_buffers   4 256k;

    proxy_busy_buffers_size   256k;

    fastcgi_buffer_size 64k; #need to increase phpfpm buffer size

    fastcgi_buffers 8 128k;

    }

**Varnish vcl's can be generated from magento admin panel**

**NOTICE:** before clicking "Export VCL for Varnish *", please, fill in all information above and save it, that magento vcl code generator could substitute placeholders with right values.

**NOTICE:** in varnish.vcl we should fix the next line at the top of the file:

**From** `.url = "/pub/health_check.php";` **To** `.url = "/health_check.php";`

![https://i.ibb.co/kc9y93b/varnish-vcl.png](https://i.ibb.co/kc9y93b/varnish-vcl.png)

**NOTICE:** It takes 10-20 seconds for varnish loading, after varnish starting - you will always get 503 error from varnish during varnish heating. So, just wait a little bit.

The last step, it's to setup cache:clean command.

`bin/magento setup:config:set --http-cache-hosts=varnish:6081`

This command writes the next content to the env.php

`'http_cache_hosts' => [['host' => 'varnish', 'port' => '6081']]`

CURL command to purge the varnish via cli from host machine ("host.docker.gateway:172.28.0.1" is added to acl in varnish.vcl)

`curl -XPURGE -H "X-Magento-Tags-Pattern: .*" localhost:80`

The valid varnish setup should return the next http headers for cached pages:

`age: 973`

`x-magento-cache-control: max-age=86400, public, s-maxage=86400`

`x-magento-cache-debug: HIT`

**Useful links:**

[https://belvg.com/blog/geoip-redirect-and-varnish-in-magento-2-part-1.html](https://belvg.com/blog/geoip-redirect-and-varnish-in-magento-2-part-1.html)

[https://docs.varnish-software.com/varnish-administration-console/installation/install/](https://docs.varnish-software.com/varnish-administration-console/installation/install/)

[https://www.varnish-software.com/wiki/content/tutorials/varnish/sample_vclTemplate.html](https://www.varnish-software.com/wiki/content/tutorials/varnish/sample_vclTemplate.html)

**Ways for improvement:**

Compile geoip lib to default varnish image

Remove hardcoded host machine ip -> **host.docker.gateway:172.28.0.1**

**TROUBLESHOOTING:**

If varnish returns 503 error always, please, go bypassing varnish port (for example 8080 port) to this url:
http(s)://example.com/health_check.php - this url should't return 500 errors

To purge varnish cache via cli you can use this command:

`curl -XPURGE -H "X-Magento-Tags-Pattern: .*" localhost:80`