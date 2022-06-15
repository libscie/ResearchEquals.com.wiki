Welcome to the ResearchEquals.com wiki! 

We are still figuring out the structure, so in order to prevent making too many pages it's going to start out right here until we figure out what pages are needed.

# Dependencies

You can find the latest on dependencies involved in this project below. We separate this just like the [`package.json`](https://github.com/libscie/ResearchEquals.com/blob/main/package.json), based on main dependencies and developer dependencies (`devDependencies`). 

Dependency upgrades are managed using `dependabot`, so pull requests will come in on a regular basis. Use the lists below as a starting point if something doesn't make sense 😊 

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
### `dagre`
### `eslint`
### `filesize`
### `form-data`
### `formik`
### `husky`

This is a candidate for moving to devDependencies potentially.

### `markdown-it`
### `moment`
### `passport-orcid`
### `pdfjs-dist`

Needed for `@react-pdf-viewer/core` to function.

When upgrading, please ensure the hardcoded links to `pdfjs-dist` are update accordingly. For example:

```jsx
<Worker workerUrl="https://unpkg.com/pdfjs-dist@x.y.z/build/pdf.worker.min.js">
```

### `postcss`
### `postmark`
### `prisma`
### `quirrel`

Used to run periodic jobs.

Before being acquired, we ran this through Quirrel.dev itself - now we host our own instance over at Railway.

### `react`
### `react-cookie-consent`
### `react-dom`
### `react-flow-renderer`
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
### `rehype-katex`
### `remark-gfm`
### `remark-math`
### `stripe`
### `tailwindcss`
### `typescript`
### `xml-js`
### `zod`

## Developer dependencies

### `@types/react`
### `lint-staged`
### `prettier`
### `prettier-plugin-prisma`
### `prettier-plugin-tailwindcss`
### `pretty-quick`

