Currently our deployments run in containers. We have two deployment mechanisms we look to harmonize in our second version as serverless, to make . 

Specifically:

1. **Production deployment** - Flightcontrol auto deploys the `main` branch on AWS
2. **Preview environments** - Heroku auto deploys each pull request automatically (self destructs after ~24 hours)

Both deployment mechanisms are mission critical in their own ways. We rely on 

## Production

- Production deployments **must be fail safe**. For our purposes this means that the website must remain functioning if the latest deployment fails. 

## Preview

- Preview deployments must be created for each pull request. Preferably remote.
- Preview deployments are perfect arena's for proactive testing
    - A11y testing
    - Lighthouse scoring