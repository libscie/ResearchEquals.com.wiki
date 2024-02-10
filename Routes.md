There are a bunch of paths in the application. Here we provide an easy to navigate overview. Here we also document any quirks we notice.

## `/`

## `/api`

## `/modules/[suffix]`
    
## `/[handle]`

## `/admin`

This is a special route. Only users with the role `SUPERADMIN` can access this.

Please note that you may need to logout and log back in for this to become active after you've been upgraded to `SUPERADMIN`.

## Quirks

As with any piece of software, there are quirks that are important to know but difficult to discover/observe. Below an enumeration of quirks that we have noticed while creating and maintaining this repository:

- Automated deployments on Heroku **will** send emails with broken links (e.g., verification of account email). This is a result of Heroku deployment apps having a priori not known URLs