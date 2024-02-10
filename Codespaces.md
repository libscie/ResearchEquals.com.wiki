Codespaces are virtual development environments that can be accessed remotely. All secrets (like database URL, API tokens) are stored remotely as well, which means you need to do less setup work. 😊 Moreover, you can access the interactive development environment from your VSCode locally as well as on the browser, meaning you can work in virtually any way you'd like.

We make codespaces available to our maintainers as a perk. To be able to access codespaces after becoming a maintainer, the following things need to be completed:

- [ ] Maintainer is a member of the @libscie organization
- [ ] Maintainer is granted access privileges to codespaces

Please note the following quirks while using codespaces:

* Your environment times out after 60 minutes of inactivity
* Codespaces are paid for by the hour - we have a spending limit to prevent unhappy accidents

If any questions come up, feel free to discuss this in the Discord channel. Nothing is set in stone, a lot of things have their reasons (see [Chesterton's fence](https://fs.blog/chestertons-fence/)), and things change. So if the spending limit needs to be updated, timeouts need to be adjusted, raise it and we can revisit the thing. 

## Testing Stripe in Codespaces

You can test Stripe payment in Codespaces, by running the CLI from a Docker image:
```
docker run --network="host" --rm -it stripe/stripe-cli listen --forward-to localhost:3000/api/stripe_webhook --api-key $STRIPE_SECRET_KEY
```
