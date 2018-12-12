Having trouble? Hopefully the following will help:

## Using Cognitive Service containers in a corporate network
In a corporate network, proxies and custom DNS servers can interfere with normal operation of containers.

### Running with a custom DNS server
When a Docker chooses an IP address range for a container, it may choose a range that includes your custom DNS server. This means requests to that server will be trapped in the container's local network, preventing outbound HTTP traffic.
In this case, Docker recommends [Changing which network address ranges Docker chooses](https://success.docker.com/article/how-do-i-influence-which-network-address-ranges-docker-chooses-during-a-docker-network-create).

### Running behind a Proxy
When run behind a proxy, the containers may fail to connect with the billing endpoint. To avoid this, you can provide your proxy information in the form of environmental variables or runtime arguments when creating a container:
#### Proxy Settings As Environmental Variables
```bash
docker run --rm -it -p 5000:5000 -e HTTP_PROXY=http://myproxy:8080 containerpreview.azurecr.io/microsoft/cognitive-services-sentiment:latest Eula=accept ApiKey=<apikey> Billing=<endpoint>
```
Or, if your proxy requires credentials, they can be provided with `HTTP_PROXY_CREDS`
```bash
docker run --rm -it -p 5000:5000 -e HTTP_PROXY=http://myproxy:8080 -e HTTP_PROXY_CREDS=username:password containerpreview.azurecr.io/microsoft/cognitive-services-sentiment:latest Eula=accept ApiKey=<apikey> Billing=<endpoint>
```
#### Proxy Settings As Runtime Arguments
```bash
docker run --rm -it -p 5000:5000 containerpreview.azurecr.io/microsoft/cognitive-services-sentiment:latest Eula=accept ApiKey=<apikey> Billing=<endpoint>  HTTP_PROXY=http://myproxy:8080 HTTP_PROXY_CREDS=username:password
```