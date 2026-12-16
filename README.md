# backtrack

Track where your time goes and which goal it moves forward. Your goals are drawn as a neuron: each goal is a branch, each kind of action a twig, and every 15 minutes grows a dot. A task can count toward several goals: its time is split between them and their branches are connected. Replay shows your days as dots flowing into your goals.

Live: https://www.sophiali.us/backtrack

## Run it

Everything is in `index.html`. Open it in a browser. There is no build step and nothing to install.

## Your data

Entries are saved in the browser's `localStorage`, tied to the address you open the app from. Nothing is sent to a server and there is no sync. Use **All history and backup** in the app to download or restore a backup.

## Deploy

Pushing to `main` deploys to Vercel. The page at `www.sophiali.us/backtrack` is a rewrite from the website project to this one.
