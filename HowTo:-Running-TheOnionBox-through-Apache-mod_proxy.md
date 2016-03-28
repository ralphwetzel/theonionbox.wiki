## HowTo: Running TheOnionBox through Apache mod_proxy

This tutorial explains the steps necessary to operate The Onion Box behind a proxy, in particular behind Apache with mod_proxy.

This is a feature supported by The Onion Box as of Release [v2.1.2](https://github.com/ralphwetzel/theonionbox/releases/tag/v2.1.2).

***

The initial prerequisite to operate The Box with mod_proxy is ... to correctly configure mod_proxy:

For the following example lets assume that your Onion Box is at `192.168.178.46:8080` in your local (home) network.
You're logged into the server acting as the proxy. Apache is already installed on this server.

To configure mod_proxy edit the configuration file `httpd.conf` and uncomment the following lines:

    LoadModule proxy_module modules/mod_proxy.so 
    LoadModule proxy_ajp_module modules/mod_proxy_ajp.so 
    LoadModule proxy_http_module modules/mod_proxy_http.so

At the end of `httpd.conf` add the following line to define the proxy operation:

    ProxyPass <proxyname> <endpointURL>

Regarding our example you would define

    ProxyPass "/theonionbox" "http://192.168.178.46:8080"

After a restart of Apache, browsing to `localhost/theonionbox` on your proxy server should then redirect to `http://192.168.178.46:8080`. Doing so should open the Login page of the Box - yet it looks scrumbled and doesn't operate as it should.

To solve that issue you have to set the parameter `proxy_path` in your `theonionbox.cfg` configuration file to match the `<proxyname>` you defined earlier:

    # Per default, the Box operates at the root level of a domain e.g. http://localhost:8080/.
    # If you intend to operate it (behind a proxy!) at a deeper level (e.g. @ http://my.server.com/theonionbox/)
    # you have to define that base path here. You are not limited to a single path element.
    # Please assure that this is an absolute filepath yet without the domain:port, beginning with a leading slash,
    # no trailing slash, no quotation marks:
    proxy_path = /theonionbox

Now everything should work as expected.

If you're interested in further (technical) details you might refer to the [issue notification] (https://github.com/ralphwetzel/theonionbox/issues/10#issuecomment-201503958) that lead to the introduction of this feature. Thanks to [Sven] (https://github.com/svengo) for his support!.