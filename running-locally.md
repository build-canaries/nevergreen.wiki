# Jar

If you'd like to run it yourself then you can run the jar file by using the commands listed below:

```
wget $( curl https://api.github.com/repos/build-canaries/nevergreen/releases/latest | grep browser_download_url | head -n 1 | cut -d '"' -f 4 )
java -jar nevergreen-standalone.jar
```

Nevergreen runs on port `5000` by default.

## Environment variables

* `PORT`
* `AES_KEY`

### PORT

This changes the port Nevergreen listens on and can be set to any valid port number.

```
PORT=4000 java -jar nevergreen-standalone.jar
```

### AES_KEY

If you are using authentication with your CI server, it is strongly recommended to override the default AES key that Nevergreen uses to encrypt your passwords. The password must be 16bits and you can [generate one here](http://www.cryptool-online.org/index.php?option=com_cto&view=tool&Itemid=136&lang=en), ensure it is 16 characters with no special characters.

```
AES_KEY="some-generated-key" java -jar nevergreen-standalone.jar
```

# Docker

Nevergreen is also available on Dockerhub. You can access it [here](https://registry.hub.docker.com/u/buildcanariesteam/nevergreen/).

# OS Package

You can also generate OS packages such as RPMs and DEBs using the [nevergreen-ospackage repo](https://github.com/build-canaries/nevergreen-ospackage)