# Contact Form

## Elevvo Internship 2026 - Task 2

A simple and responsive contact form created with HTML, CSS, and vanilla JavaScript.

Designed and created by: dkrain
Contact: [https://dkrain.netlify.app/](https://dkrain.netlify.app/)

---

## How to Use

This contact form is designed to be easily integrated into any existing website. Follow these steps to set it up:

### 1. File Structure

The project consists of three files:

*   `index.html`: The main HTML structure of the contact form.
*   `style.css`: The stylesheet for the form.
*   `script.js`: The JavaScript for form validation and dynamic behavior.

### 2. Integration

1.  **Copy the Files:** Copy `index.html`, `style.css`, and `script.js` into your project directory.
2.  **Link the Stylesheet:** Make sure the `index.html` file correctly links to the `style.css` file in the `<head>` section:
    ```html
    <link rel="stylesheet" href="style.css">
    ```
3.  **Link the Script:** Ensure the `index.html` file correctly links to the `script.js` file at the end of the `<body>` section:
    ```html
    <script src="script.js"></script>
    ```

### 3. Customization

*   **HTML:** You can modify the `index.html` file to add or remove form fields. The form is built with standard HTML elements and should be easy to edit.
*   **CSS:** The `style.css` file contains all the styles for the form. You can change the colors, fonts, and layout to match your website's design.
*   **JavaScript:** The `script.js` file handles form validation. The validation is straightforward and can be extended to include more complex rules if needed.

### 4. Form Submission

Currently, the form displays an alert when successfully submitted. To integrate it with a backend service or email provider, you will need to modify the `contactForm.addEventListener('submit', ...)` function in `script.js` to send the form data to your desired endpoint using an AJAX request (e.g., with the `fetch` API).
