This page includes frequently-asked questions about docker-magento.

* <a href="#userpassword">What is username and password in installer?</a>
* <a href="#adminuri">What is admin panel URL?</a>
* <a href="#production">Is it possible to use docker-magento for production?</a>

<a name="#userpassword" />

**What is username and password in installer?**

>Username and password are your Magento public and private key. You can set them up at Magento Marketplace authentication (details in the [DevDocs](http://devdocs.magento.com/guides/v2.0/install-gde/prereq/connect-auth.html)). 

<a name="#adminuri" />

**What is admin panel URL?**

> The admin URL is auto-generated at install time. You an get the admin URL by running:

> `bin/magento info:adminuri`

<a name="#production" />

**Is it possible to run docker-magento in production?**

> For security reasons it is not recommended to run docker-magento in production. Also currently mkcert works only giving certificates for your localhost and does not have [ACME-server](https://github.com/FiloSottile/mkcert/issues/154).