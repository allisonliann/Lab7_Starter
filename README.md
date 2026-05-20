# Lab 7 Starter

## Name: Allison Lian

Q1. Where would you fit your automated tests in your Recipe project development pipeline? Select one of the following and explain why.

Within a GitHub Action that runs whenever code is pushed because this catches bugs immediately when new code is added before being merged to main. Manual testing before push depends on humans, who can make mistakes, and testing after development makes bugs costly to fix as they are found late. Therefore, CI/CD automation helps make sure each push is validated consistently and reliably.

Q2. Would you use an end to end test to check if a function is returning the correct output? (yes/no)

No, because end-to-end testing is used to simulate user interaction in the **full** browser UI, but for checking a function's return value itself, use a unit test.
