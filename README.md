# Security labs

Sometimes I read a detection rule and think, wouldn't the app do that anyway?

Other times it's the opposite. I read a rule that lets a request through and wonder, who checked that the user agreed to it?

These are the labs I build to find out. I drew a short version of each one. Download [The note in the photo pile](https://github.com/Bbuju055/web-takeover-detection/blob/main/docs/explainer.html) or [The badge and the note](https://github.com/Bbuju055/oauth-token-exchange-lab/blob/main/docs/explainer.html) and open it in a browser. Both work offline.

## [Detecting a web app takeover that finishes in minutes](https://github.com/Bbuju055/web-takeover-detection)

A web app writes a PHP file, reads the database password and queries the database. Would you page someone?

I would have. Then I installed a harmless plugin.

With PHP's opcache off, the plugin install did all three. With it on, the false alarm went away, but I missed one of the attacks too. I ended up following the file the app wrote, even when a different worker ran it.

**What surprised me most was how little time there was to act.** In one recording the script connected to the database 11 milliseconds after the request that would have raised the alert. In the other it took 5. So I tried to stop the script running in the first place.

You can [replay the recordings](https://github.com/Bbuju055/web-takeover-detection#run-it) with Python 3.10 or later. The [design decisions](https://github.com/Bbuju055/web-takeover-detection/blob/main/docs/design-decisions.md) cover what I tried, what broke and what still gets past the detector.

## [What if someone else chooses what an OAuth client asks for?](https://github.com/Bbuju055/oauth-token-exchange-lab)

I give an app permission to read a file. It asks for permission to change it. I check the signature on the request and it's the right one.

That tells me the app really did ask. Did I ever say yes?

I modelled a small part of OAuth token exchange in Tamarin and Alloy. I let someone else choose what the app asked for, then left out one check at a time at the service that hands out the tokens.

**I left out one check and two failed.** The service gave the app permission to do something I'd never allowed anyone to do. That also meant I'd never allowed this particular app to do it. I'd written two rules that caught the same mistake.

You can [run both models](https://github.com/Bbuju055/oauth-token-exchange-lab#run-it) with Docker. The [design decisions](https://github.com/Bbuju055/oauth-token-exchange-lab/blob/main/docs/design-notes.md) cover what I assumed, what I checked and where the examples stop.
