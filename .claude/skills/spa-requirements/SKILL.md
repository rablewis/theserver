---
name: spa-requirements
description: Update the Take-off SPA requirements document (`Take-off/docs/requirements.md`)
disable-model-invocation: true
---

# Requirements Document

The Take-off project contains a requirements document located at `docs/requirements.md`. This document outlines the high-level features and functionalities of the web application, including descriptions of the user interface elements, their interactions, and the overall behavior of the application in response to user actions.

# Instructions

Update the `docs/requirements.md` file to reflect changes in the application's features, user interface, and interactions. The update might reflect planned changes in the application, or they might reflect changes that have already been made.

- Determine from the context whether the changes to be made are based on planned updates to the application or if they are based on changes that have already been implemented.
- If the changes are based on planned updates to the application, update only the sections of the requirements document that relate to the planned changes.
- If the changes are based on updates that have already been implemented, analyse differences between the current state of the application software and the documented requirements to identify what to change in the document.
- For changes based on updates that have already been implemented, determine from the context whether specific areas of the application should be the focus of the update; if so, update only the related sections of the requirements document.
- If the context indicates that an overall update of the requirements document is needed, based on differences from the current state of the application, perform a comprehensive comparison of the current application with the requirements document and update the requirements document to reflect the current state of the application.
- Minimise changes to the organisation of the requirements document.
- The requirements document should describe the operation of the features of the web application at a high level, focusing on what the user can see and do.
- Include descriptions of what is displayed on the screen and what information it conveys.
- Include descriptions of all buttons or links that respond to user clicks and describe how the application behaves when they are clicked.
- Describe the behaviour of any other elements on the screen that respond to user interaction (mouse and keyboard events).
- Do not include the text of tooltips for buttons or other clickable elements. That level of detail is not necessary in the requirements document.
- Do not include the text of instruction text. Only include specifications for where and when instruction text is displayed, possibly with a general description of the content.
- Do not include the text of error messages. Only include specifications for where and when error messages are displayed, possibly with a general description of the content.
- Do not include the exact placeholder text for input fields.
- Do not include details of visual styling in the requirements document. For example, references to specific colours, fonts and highlighting should generally be avoided.
- Do not include technical implementation details in the requirements document. For example, references to specific HTML elements such as "canvas" or "svg" should generally be avoided.
- Keep the content of the requirements document organised into two main sections: Layout and Functionality. The Layout section should describe the pages of the application and their basic layout, while the Functionality section should describe the features and interactions of the application in more detail.
- The Layout section should list the pages of the application and give a summary of what each page is used for or what is displayed on it and how the user reaches the page.
- The Layout section should also describe any modal dialogs that the pages display, including what each is used for and what is displayed on it. (Simple confirmation dialogs or alerts are described inline with the functionality they relate to and do not need to be included in the Layout section.)
- For each page, the names and details of the basic layout sections it contains are provided, including what is contained in each layout section.
- The Functionality section should have subsections for each major feature of the application (e.g., Loading a PDF, Drawing Navigation, Changing Modes, Legend Processing, Marking Symbols, etc.) and describe the behaviour of the application in response to user interactions related to each feature.
- Describe the layout and behaviour of the software. Avoid referring to user interface elements that are absent or to behaviour that the software does not have.
