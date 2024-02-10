> [!WARNING]  
> This page is deprecated and may be removed soon.

# Why we want automated tests

1. Our [[theory of change](https://libscie.org/theory-of-change/)](https://libscie.org/theory-of-change/) identifies community efforts as a key enabler of success. It also identifies that technology changes as a potential risk for maintenance and development. Thus, it is in our interest (a) to make participating in the development of ResearchEquals as easy as possible for our community, and (b) to make the process of maintaining and testing the app as easy as possible. Automated tests can help us achieve our goals.
2. Currently, we test our app manually. We click around the app to make an account, post drafts, publish, and see if they work. Any change (even a small one) to the source code requires manual testing to make sure that the app is working properly. These manual tests add overhead time, costs, repetitive tasks, and chances of human errors.
3. Automated tests can mitigate these issues, helping us increase our confidence in our code base, developer experience, software reliability—further making it easier for new developers to join our project.   

# How automated tests can help us

Automated tests can help us:

1. Speed up code reviews 
2. Standardise testing procedures
3. Reduce threshold for participation
4. Reduce ambiguity and mental load for developers about whether there was sufficient testing
5. Increase confidence in our source code
6. Adapt quickly to changes in technology

# Our goal is not to eliminate manual testing

The goal of developing automated tests is to (a) improve community participation and (b) safeguard from technology changes.

We don’t want to confuse this goal as eliminating manual testing. In practice, we may convert manual testing to automated tests, but the process should be with our goals in mind. If leaving a manual test better achieves our goals compared to writing a complex, unsustainable automated tests, we may want to retain the manual test.

# How we develop automated tests

We will use Jest for developing automated tests since the current codebase is already setup to run Jest. Note that the Blitz team is discussing whether using [[Vitest](https://vitest.dev/)](https://vitest.dev/), instead of Jest, is a better strategy (see https://github.com/blitz-js/blitz/issues/3835).

We focus on priority areas 1 and 2, because they are high value to the business and right now they are low-cost in terms of engineering. We pick the low hanging fruit to build momentum and learn more about automated testing.

## Priority Areas

1. DB mutations
2. DB queries
3. Stripe webhooks
4. UI components
5. Mailers 

## Steps

1. Identify a need for developing an automated test, and a test type. (e.g., “We want to increase confidence on database mutations.”, “We want to write a unit test for a DB mutation”)
2. Create a GitHub issue to describe the need and the type of a test
3. Develop an automated test. Save the test file in the `/test` directory.
4. Create a pull request, requesting a review from a maintainer. Once ready, the new test will be merged to main.

# Types of tests and possible opportunities for tests

## Unit tests

Unit tests test an individual unit of code (unit). For the unit testing, we may want to prioritise writing automated tests on the database mutations, since they have a direct impact on user data.

1. DB functions - without actually querying the DB (mocking or dependency injection)
    1. Mutations
    2. Stripe webhooks
    3. Queries
2. UI Components

## Integration tests

Integration tests test if two or more units of code work together as expected. Integration tests can include database mutations and queries with actually performing queries. 

1. DB functions - with actually querying the DB
    1. Mutations 
    2. Queries
2. Mailer functions

## Snapshot tests

[[Snapshot testing](https://jestjs.io/docs/snapshot-testing)](https://jestjs.io/docs/snapshot-testing) verifies if a UI component is rendered as expected. For each UI change, we need to update the UI snapshot. Snapshot testing may be useful for preventing design drifts (e.g., z-index issues).

1. UI Components 
2. Pages

# Existing tests

1. DB-related
    1.  `resetPassword.test.ts`  - Checks the DB mutation for resetting a password
    2. `forgotPassword.test.ts` - Checks the DB mutation for doing the forgot password routine
2. Pages:
    1. `index.test.ts` - It is currently an empty file, and thus being skipped 

# Resources

- [[Liberate Science - Theory of Change](https://libscie.org/theory-of-change/)](https://libscie.org/theory-of-change/)
- [[Blitz’s discussion thread about switching from Jest to Vitest](https://github.com/blitz-js/blitz/issues/3835)](https://github.com/blitz-js/blitz/issues/3835)
- [[Next.js Testing Documentation](https://nextjs.org/docs/testing)](https://nextjs.org/docs/testing) — Mentioning Cypress, Playwright, Jest, and Vitest