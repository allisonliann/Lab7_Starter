# Lab 7 Starter

## Name: Allison Lian

Q1. Where would you fit your automated tests in your Recipe project development pipeline? Select one of the following and explain why.

Within a GitHub Action that runs whenever code is pushed because this catches bugs immediately when new code is added before being merged to main. Manual testing before push depends on humans, who can make mistakes, and testing after development makes bugs costly to fix as they are found late. Therefore, CI/CD automation helps make sure each push is validated consistently and reliably.

Q2. Would you use an end to end test to check if a function is returning the correct output? (yes/no)

No, because end-to-end testing is used to simulate user interaction in the **full** browser UI, but for checking a function's return value itself, use a unit test.

Q3. What is the difference between navigation and snapshot mode?

Navigation mode analyzes the page as it load from scratch so it measures the load time, JS execution, network requests, and overall performance from the very start, thus capturing the full lifecycle. On the other hand, snapshot mode analyzes the page in its current state at a particular moment, so it does not reload or measure load performance. Snapshot mode is good for detecting accessibility issues in the current DOM state but it cannot measure JS performance or how the page changes over time.

Q4. Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.

1. Accessibility (90/100): internationalization and localization; the <html> element does not have a [lang] attribute so there are opportunities to improve the interpretation of our content by users in different locales/regions. Add a lang attribute to the html element.
2. SEO (91/100): content best practices; document does not have a meta description so we can format our HTML in a way that enables crawlers to better understand our app's content. SEO checks ensure our page is following basic search engine optimization advice. Add a meta description to the document to help search engines understand and display the page in search results which would improve discoverability.
3. Use efficient cache lifetimes for static assets: Lighthouse flagged this under Performance Insights with estimated savings of 10 KiB so setting proper cache headers on images and other static resources would mean returning visitors don't have to re-download unchanged files, thus the page would load faster on repeated visits.
