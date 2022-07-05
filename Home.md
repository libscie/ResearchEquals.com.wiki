Welcome to the ResearchEquals.com wiki! 

We are still figuring out the structure, so in order to prevent making too many pages it's going to start out right here until we figure out what pages are needed.

# Codespaces

Codespaces are virtual development environments that can be accessed remotely. All secrets (like database URL, API tokens) are stored remotely as well, which means you need to do less setup work. 😊 Moreover, you can access the interactive development environment from your VSCode locally as well as on the browser, meaning you can work in virtually any way you'd like.

We make codespaces available to our maintainers as a perk. To be able to access codespaces after becoming a maintainer, the following things need to be completed:

- [ ] Maintainer is a member of the @libscie organization
- [ ] Maintainer is granted access privileges to codespaces

Please note the following quirks while using codespaces:

* Your environment times out after 60 minutes of inactivity
* Codespaces are paid for by the hour - we have a spending limit to prevent unhappy accidents

If any questions come up, feel free to discuss this in the Discord channel. Nothing is set in stone, a lot of things have their reasons (see [Chesterton's fence](https://fs.blog/chestertons-fence/)), and things change. So if the spending limit needs to be updated, timeouts need to be adjusted, raise it and we can revisit the thing. 

# Deployment

We maintain a staged deployment process for quality assurance. Production 

## Production

ResearchEquals is deployed on a continuous basis using [Flightcontrol](https://flightcontrol.dev/).

## Testing

# Routes

There are a bunch of paths in the application. Here we provide an easy to navigate overview.

## `/api`

## `/modules/[suffix]`

## `/[handle]`

## Dependency upgrades

Upgrades are important to maintain an up-to-date codebase. This helps us:

- Fix known security issues
- Introduce improvements as we're downstream from a lot of code
- Reduce risk by continuously checking upgrades

Please verify the following checklists if you're upgrading a dependency as provided by `dependabot`.

### Major

- [ ] Do the release notes indicate relevant breaking changes?
- [ ] Does the Heroku deploy complete?
- [ ] Does the functionality the dependency provides still function as expected?
- Anything off?

### Minor

- [ ] Do the release notes indicate relevant breaking changes?
- [ ] Does the Heroku deploy complete?
- [ ] Does the functionality the dependency provides still function as expected?
- Anything off?

This also checks for breaking changes as not everybody follows [SemVer](https://semver.org/) correctly, where only major versions can have breaking changes.

### Patch

- [ ] Does the dependabot compatibility score provide reason for concern?
![Screenshot 2022-06-27 at 22 29 26](https://user-images.githubusercontent.com/2946344/176030435-bc70ce9a-cfc6-4869-8373-bc23ec83c283.png)
- [ ] Does the Heroku deploy complete?
- [ ] Does the functionality the dependency provides still function as expected?
- Anything off?

## Quirks

As with any piece of software, there are quirks that are important to know but difficult to discover/observe. Below an enumeration of quirks that we have noticed while creating and maintaining this repository:

- Automated deployments on Heroku **will** send emails with broken links (e.g., verification of account email). This is a result of Heroku deployment apps having a priori not known URLs