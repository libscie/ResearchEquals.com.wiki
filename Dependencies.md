You can find the latest on dependencies involved in this project below. We separate this just like the [`package.json`](https://github.com/libscie/ResearchEquals.com/blob/main/package.json), based on main dependencies and developer dependencies (`devDependencies`). 

Dependency upgrades are managed using `dependabot`, so pull requests will come in on a regular basis. Use the lists below as a starting point if something doesn't make sense 😊 If you're looking to do an upgrade, please check the [`Dependency upgrades` page]().

🟥 🚧 _This list is a work in progress at the moment_

## Main dependencies

### `@algolia/autocomplete-js`
### `@carbon/icons-react`
### `@faker-js/faker`
### `@floating-ui/dom`
### `@headlessui/react`
### `@prisma/client`
### `@react-pdf-viewer/core`
### `@stripe/stripe-js`

Candidate for deletion - unclear what functionality it serves over stripe

### `@tailwindcss/forms`
### `@tailwindcss/line-clamp`
### `@uploadcare/react-widget`
### `algoliasearch`
### `autoprefixer`
### `axios`

Used to send CrossRef XML data in a PUT request.

### `blitz`
### `concurrently`

Used to run multiple processes during development.

Candidate for moving to `devDependencies`.

### `dagre`
### `eslint`

Used to lint code. 

Candidate for moving to `devDependencies`.

### `filesize`

Used to render readable filesizes in the interface.

### `form-data`
### `formik`
### `husky`

Helps run pre-commit and pre-push hooks.

This is a candidate for moving to devDependencies potentially.

### `markdown-it`
### `moment`
### `passport-orcid`

Used to connect accounts to ORCID.

### `pdfjs-dist`

Needed for `@react-pdf-viewer/core` to function.

When upgrading, please ensure the hardcoded links to `pdfjs-dist` are update accordingly. For example:

```jsx
<Worker workerUrl="https://unpkg.com/pdfjs-dist@x.y.z/build/pdf.worker.min.js">
```

### `postcss`
### `postmark`

Used to send transactional and broadcast emails using [Postmark](https://postmarkapp.com/).

### `prisma`


### `quirrel`

Used to run periodic jobs.

To add new periodic jobs, please see the documentation. Best way is to add a custom API route to test the query in first. For example:

```js
import { BlitzApiHandler } from "blitz"
import db from "db"

const handler: BlitzApiHandler = async (req, res) => {
  const module = await db.module.findMany({})

  res.statusCode = 200
  res.setHeader("Content-Type", "application/json")
  res.end(JSON.stringify(module))
}

export default handler
```

Before being acquired, we ran this through Quirrel.dev itself - now we host our own instance over at Railway based on [our own fork](https://github.com/libscie/quirrel).

### `react`
### [`react-cookie-consent`](https://github.com/Mastermindzh/react-cookie-consent)

Used to deal with consent for optional cookies.

### `react-dom`
### `react-flow-renderer`

Used to generate module maps.

### `react-helmet`
### `react-hot-toast`
### `react-instantsearch-dom`

Candidate for deletion - unclear what function it fulfills (but deletion needs to be tested).

### `react-markdown`
### `react-media-hook`
### `react-syntax-highlighter`
### `react-tooltip`
### `react-xarrows`
### `recharts`

Used to create charts for the `/stats` page.

### [`recoil`](https://recoiljs.org/)

Used to manage state in the app. 

If you're looking to learn how `recoil` works, [check out this free course](https://learnrecoil.com/).

### [`recoil-persist`](https://www.npmjs.com/package/recoil-persist)

Effect used to store recoil state in `localStorage`. 

Candidate for deletion if we implement in our own project. Used primarily for convenience's sake.

### `rehype-katex`
### `remark-gfm`
### `remark-math`
### `stripe`

Used for payment integrations.

Cannot be tested with automated deployments, because this needs Stripe webhooks to be active. Because Heroku deployment apps have a priori not known URLs, we do not have a priori accepted webhooks.

To run a test webhook locally you need to run (install [stripe-cli](https://stripe.com/docs/stripe-cli) first):

```
stripe listen --forward-to localhost:3000/api/stripe_webhook
```

If you want to test this, you can use the following test creditcard

```
CC Nr: 4242 4242 4242
Expiration date: 10/30
CVC: 000
```

See also the [Stripe docs](https://stripe.com/docs/testing#testing-interactively).

### `tailwindcss`
### `typescript`
### `xml-js`
### `zod`

Used to validate input.

## Developer dependencies

### `@types/react`
### `lint-staged`
### `prettier`
### `prettier-plugin-prisma`
### `prettier-plugin-tailwindcss`
### `pretty-quick`