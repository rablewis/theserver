---
name: e2e-tests
description: Update end-to-end test definitions for the Take-off SPA (in `Take-off/docs/end-to-end-tests.md`) to align with the current SPA requirements document.
disable-model-invocation: true
---

# End-to-End Test Definitions

The Take-off project contains end-to-end test definitions located at `docs/end-to-end-tests.md`. These test definitions outline the scenarios and expected outcomes for testing the web application as a whole, ensuring that all components work together as intended. The set of playwright tests implemented for the application is based on these test definitions.

# Instructions

Compare end-to-end-test.md and requirements.md to identify any discrepancies between the test definitions and the requirements document. Update the end-to-end test definitions to align with the current requirements document. Test definitions in end-to-end-tests.md should be grouped into sections that generally follow the organisation of the requirements document. The test definitions should each have a unique name and a description of the test scenario, along with the expected outcome. Each test definition should describe a single test rather than two or more related tests. Give each test definition a unique ID made up of a prefix with 3 uppercase letters, a hyphen and a number. The prefix should be an abbreviation of the section name the test definition appears in. Once assigned, a test definition's ID should not change unless it is moved to a different section of the document.

## Functionality Covered by End-to-End Tests

The following types of functionality should normally be covered by end-to-end tests:

- Changes in the layout and content of pages in response to user actions
- Steps required to complete user tasks

## Functionality Excluded from End-to-End Tests

The following types of functionality should not normally be tested by end-to-end tests:

- Disabling user interface elements when they are not applicable
- Hiding user interface elements when they are not applicable
- Behaviour for edge cases when the behaviour is the same as for normal cases
- Placeholder text in input fields

These types of functionality should be tested by unit tests only, except when it is difficult or impossible to test using unit tests and they can be tested by end-to-end tests instead.

