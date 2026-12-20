# Contact Us Form: HTML Forms, GET Preview, and Client-Side Validation

Week 3 assignment for **CS 2205: Web Programming** at the University of the People.

A contact form for a company website. It collects a visitor's name, email, phone number, and message, plus a preferred contact method and an inquiry type. Input is checked in the browser before anything is sent.

**Live demo:** https://swe-kileo.github.io/web-programming-unit3-contact-form/ *(after enabling GitHub Pages, see below)*

## Features

- **Submit (POST):** sends the data to a test endpoint (`https://httpbin.org/post`). POST keeps personal details out of the URL.
- **Preview (GET):** the Preview button uses `formmethod="get"` to reload the same page with the entered data in the query string. The page then shows a read-only preview and refills the form so nothing has to be retyped.
- **Client-side validation:**
  - Name and message cannot be empty or only spaces
  - Email must match a stricter pattern than `type="email"` (a dot is required in the domain)
  - Phone number must be exactly 10 digits
  - A contact method and an inquiry type must be chosen
- Error messages appear under each field. All problems show at once and focus moves to the first invalid field.
- Accessible: labels tied to fields with `for`, `aria-describedby`, `aria-live`, and `aria-invalid`.
- Safe output: preview values are written with `textContent`, never `innerHTML`.

## Technologies

HTML5, CSS3, and vanilla JavaScript in a single file. No libraries or build step.

## Run it

1. Clone the repo:
   ```bash
   git clone https://github.com/SWE-Kileo/web-programming-unit3-contact-form.git
   ```
2. Open `index.html` in any modern browser.

> **Note:** The form posts to a public echo service. Use dummy data only when testing, and replace the `action` URL with a real server address for real use.

## Project structure

```
.
├── index.html   # markup, styles, and script
├── .gitignore
└── README.md
```

## Author

Innocent Exaud Kileo, Computer Science, University of the People

## Publish with GitHub Pages (optional)

In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. The live demo link above will work after a minute or two.
