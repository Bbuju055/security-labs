# Security labs

Sometimes I read a detection rule and think, wouldn't the app do that anyway?

These are the labs I build to find out. I try the attack, then I do the ordinary things I think might set the rule off. I keep the recordings so I can change the rule and see what I missed.

## [Detecting a web app takeover that finishes in minutes](https://github.com/Bbuju055/web-takeover-detection)

A web app writes a PHP file, reads the database password and queries the database. Would you page someone?

I would have. Then I installed a harmless plugin.

With PHP's opcache off, the plugin install did all three. With it on, the false alarm went away, but I missed one of the attacks too. I ended up following the file the app wrote, even when a different worker ran it.

**What surprised me most was how little time there was to act.** In one recording the script connected to the database 11 milliseconds after the request that would have raised the alert. In the other it took 5. So I tried to stop the script running in the first place.

You can [replay the recordings](https://github.com/Bbuju055/web-takeover-detection#run-it) with Python 3.10 or later. The [design decisions](https://github.com/Bbuju055/web-takeover-detection/blob/main/docs/design-decisions.md) cover what I tried, what broke and what still gets past the detector.
