# proxy

A Vercel configuration with no code of its own. One rewrite rule in [`vercel.json`](vercel.json) forwards every request path to a load balancer hosted on Hugging Face Spaces, so the service can be reached through a Vercel address.

## What is here

- [`vercel.json`](vercel.json): the single rewrite.

## Limits

- It adds no login, rate limit or caching rules of its own.
- Whether it works depends entirely on the backend being up. I did not send any request to it while writing this.
