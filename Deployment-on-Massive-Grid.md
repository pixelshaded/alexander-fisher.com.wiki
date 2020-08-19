If you must change environments, you need to update the CNAME on the www.alexander-fisher.com domain to point to the new environment.

* Custom Docker Image (default choice) in NY2
* Built in SSL - On
* [LetsEncrypt Addon](https://jelastic.com/blog/free-ssl-certificates-with-lets-encrypt/) installed targeting www.alexander-fisher.com
* Nginx Load Balancer 1-2 cloudlets
* Custom Docker Image - pixelshaded/symfony-site:1.3 - 1-2 cloudlets
* [Automatic Https Redirection](https://stackoverflow.com/questions/37370280/jelastic-nginx-http-to-https-redirect)



