# Security labs

Sometimes I read a detection rule and think, wouldn't the app do that anyway?

Other times it's the opposite. I read a rule that lets a request through and wonder, who checked that the user agreed to it?

These are the labs I build to find out. Each one comes with recordings or proofs you can rerun, and says what still gets through.

## [Can you detect a web shell before it reaches the database?](https://github.com/Bbuju055/web-takeover-detection)

A web app writes a PHP file, reads the database password and queries the database. Would you page someone?

I would have. Then I installed a harmless plugin.

With PHP's opcache off, the plugin install did all three. With it on, the false alarm went away, and so did six of the thirteen attacks the simple rule had caught. I ended up following the file the app wrote, even when a different worker ran it.

**What surprised me most was how little time there was to act.** Over twenty runs, the script connected to the database 3 to 75 milliseconds after the request that would have raised the alert. In sixteen of them it took 10 or less. So I tried to stop the script running in the first place. That stopped all 14 attacks that plant or change code, after I fixed a rule that a newline in a file name could get past.

You can [replay the recordings](https://github.com/Bbuju055/web-takeover-detection#run-it) with Python 3.10 or later. The [design decisions](https://github.com/Bbuju055/web-takeover-detection/blob/main/docs/design-decisions.md) cover what I tried, what broke and what still gets past the detector.

## [What can a trusted OAuth client be talked into asking for?](https://github.com/Bbuju055/oauth-token-exchange-lab)

An AI agent reads a page with instructions hidden in it, then asks for access you never approved. I check the signature on the request and it's the right one.

That tells me the agent really did ask. Did I ever say yes?

I modelled OAuth token exchange in Tamarin and Alloy, let someone else choose what the client asked for, then left out one check at a time at the service that hands out the tokens.

**My strictest rule was safe and useless.** It refused the standard's own example, where a service swaps a caller's token to reach a backend. Naming the service in the token fixes that. It still can't tell who sent the token, so a leaked one works.

You can [run both models](https://github.com/Bbuju055/oauth-token-exchange-lab#run-it) with Docker. The [design decisions](https://github.com/Bbuju055/oauth-token-exchange-lab/blob/main/docs/design-notes.md) cover what I assumed, what I checked and where the model stops.

## Prefer pictures?

I drew a short version of each lab. Download [The note in the photo pile](https://github.com/Bbuju055/web-takeover-detection/blob/main/docs/explainer.html) or [The badge and the note](https://github.com/Bbuju055/oauth-token-exchange-lab/blob/main/docs/explainer.html) and open it in a browser. Both work offline.
