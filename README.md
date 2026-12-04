# Newsletter Subscription

**Course:** BU MET CS601  
**Assignment:** 1  
**Date:** October 31, 2026  
**Student:** Tiansheng Fu

## Project Overview

This project is a newsletter subscription form developed using HTML5, CSS3, and JavaScript. Users enter their first name, last name, and email address, select a subscription package, and confirm their subscription. JavaScript validates the submitted information and displays error messages when necessary. When all fields are valid, the form is hidden and a personalized confirmation message is displayed.

## Technologies Used

- **HTML5** - Defines the structure of the subscription form.
- **CSS3** - Controls the page layout and appearance.
- **JavaScript** - Handles form submission, input validation, and the confirmation message.

## Project Files

| File | Description |
|---|---|
| `index.html` | Contains the HTML structure and subscription form. |
| `style.css` | Defines the page layout, form fields, and validation message styling. |
| `script.js` | Validates form input and handles successful submission. |
| `HTML.png` | Screenshot of the HTML validator result. |
| `CSS.png` | Screenshot of the CSS validator result. |
| `README.md` | Provides project information, run instructions, testing notes, and references. |

## Implementation Details

The form includes the following fields and validation rules:

- First and last names must contain at least two alphabetic characters.
- Email addresses are checked for a valid basic email format.
- Users must select Bronze, Silver, Gold, or Platinum.
- The subscription checkbox must be checked before submission.

JavaScript handles all form validation. The form prevents the default submission behavior, displays error messages next to invalid fields, and shows a confirmation message when all fields pass validation. The `filter()` method is used to identify invalid fields. Arrow functions are used for the validation functions and form submission handler.

## How to Run

1. Open the `CS601_HW1_Fu` folder in IDE such as visual studio code or text editor.
2. Open `index.html` in a web browser.
3. Complete the form and select **Submit**.
4. Test both invalid and valid entries to see the validation messages and confirmation message.

## Testing

The form was tested with the following cases:

- Submitting an empty form. 
- Entering names with fewer than two letters.
- Entering names containing numbers.
- Entering an invalid email address.
- Submitting without selecting a package.
- Submitting without checking the subscription box.
- Submitting with all valid information.
- Correcting invalid information and submitting again.

The HTML and CSS validation results are included as `HTML.png` and `CSS.png`. JavaScript syntax was checked in Visual Studio Code, and form behavior was tested in a browser.

## References

### `index.html`

1. GeeksforGeeks. [HTML Sign Up Form](https://www.geeksforgeeks.org/html/html-sign-up-form/)
2. Professor example. [Module 1 Form Validation Example – CodePen](https://codepen.io/mrhur/pen/WNWBONY)

### `style.css`

3. GeeksforGeeks. [Design a Survey Form using HTML, CSS and JavaScript](https://www.geeksforgeeks.org/html/design-a-survey-form-using-html-css-and-javascript/)

### `script.js`

4. GeeksforGeeks. [JavaScript Form Validation](https://www.geeksforgeeks.org/javascript/form-validation-using-javascript/)
5. GeeksforGeeks. [Validate Email Address using RegExp in JavaScript](https://www.geeksforgeeks.org/javascript/how-to-validate-email-address-using-regexp-in-javascript/)
