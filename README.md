# sign-up-form

**[Live demo](https://taariq-06.github.io/sign-up-form/)**

This is the first project in Full-Stack Web Developer path from The Odin Project Web development curriculum. The project is part of the Intermediate
HTML and CSS Course. Here I am tested to build a basic form using the knowledge I learnt about the HTML form element and why it is an integral part
of any website to capture user data. In addition, I learnt about form controls, form styling, how to structure web forms, and lastly, form validation.

The project depicted is that of a fictional AI Creative Studio. The primary layout of the page is built using flexbox, split into two sections. The left containing the image, and the right containing the core content. The form is built using Grid. I chose grid over flexbox here due to Grid's strength and convenience in building layouts with a strict structure. The only form of validation is with the input element's built in validation attributes. Namely, the pattern attribute. Where I used a regex as its value to validate that the user enters at least 1 uppercase latter, 1 lowercase letter, 1 number, 1 special character, and the entire password must consist of at least 8 characters. The image in the right section was generated using AI.

## Limitations
As of to date, the web page is not responsive, and is only fully functional for desktop/laptop viewports. The form lacks significant form validation, which can only be achieved using JavaScript. The password fields are required to be typed in the format as explained above, but there is no clear instruction to the user to enter their password in the correct format. There is only the default error messages that pop up as a result of the HTML input element's validation attributes. I plan to
re-visit this project and work on these limitations as I improve throughout the Curriculum.