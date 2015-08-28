# How to make your own monitor

If you'd like to make your own monitor page then we can provide you with a bare bones page. The page has no styling and just polls `nevergreen.io`. You can run it just by opening the file. You don't need anything else, get started with the [mvp monitor](https://gist.github.com/GentlemanHal/f10519c100f576c7169a#file-mvp-monitor-html)

The following commands allow you to run it over http:

```
git clone git@gist.github.com:f10519c100f576c7169a.git mvp-monitor
cd mvp-monitor
python -m SimpleHTTPServer
open http://localhost:8000/mvp-monitor.html
```