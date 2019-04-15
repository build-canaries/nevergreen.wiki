# Jar

If you'd like to run it yourself the easiest way is to download and run the jar file. You can manually download the [latest release](https://github.com/build-canaries/nevergreen/releases/latest) from GitHub or run the following command from the command line to download:

```
wget $( curl https://api.github.com/repos/build-canaries/nevergreen/releases/latest | grep browser_download_url | head -n 1 | cut -d '"' -f 4 )
```

Then you can run the jar using the follow standard java jar command:

```
java -jar nevergreen-standalone.jar
```

Nevergreen runs on port `5000` by default.

## Environment variables

* `PORT`
* `AES_KEY`
* `ALLOW_IFRAME_FROM`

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

### ALLOW_IFRAME_FROM

If you want to use Nevergreen via an `<iframe>` then you need to whitelist the hosts which will be using Nevergreen via an iframe. Once this environment variable is set it will be returned in the `content-security-policy` as the value of [`frame-ancestors`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors)

```
ALLOW_IFRAME_FROM=192.168.100.115:8000 java -jar nevergreen-standalone.jar
```

This will change the http headers to change `frame-ancestors` from `'self'` to your value:

`content-security-policy: default-src 'self'; .......; frame-ancestors '192.168.100.115:8000'`

### ALLOW_GITLAB_SNIPPETS_FROM

**TODO:** This is no longer required since v3.4.0, so remove once that version has been released to production

If you want to use Nevergreen to talk to a self-hosted GitLab instance to allow for configuration backups, you'll need to whitelist your host(s). Once this environment variable is set it will be present in the [`Content-Security-Policy`](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) in the `connect-src` section.

```
ALLOW_GITLAB_SNIPPETS_FROM=https://my-internal-gitlab.example.com java -jar nevergreen-standalone.jar
```

# More advanced installations

## Docker

You can also run locally by using Docker. The Nevergreen dockerfile is also available on [Dockerhub](https://registry.hub.docker.com/u/buildcanariesteam/nevergreen/).

## OS Package

You can also generate OS packages such as RPMs and DEBs using the [nevergreen-ospackage repo](https://github.com/build-canaries/nevergreen-ospackage)