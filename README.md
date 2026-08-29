# Week 4 – Enhancing Web Page Performance and Accessibility

## Project Overview

This project was completed as part of my Week 4 task during the YuvaIntern Frontend Web Development Internship.

The objective of this task was to improve the performance and accessibility of an existing static webpage. The WebCraft webpage developed during the previous tasks was revised to follow better HTML structure, accessibility practices, cleaner CSS organization, and lightweight design principles.

The main focus was to make the webpage easier to understand, navigate, and use while also avoiding unnecessary code and resources.

## Objectives

* Improve webpage structure using semantic HTML.
* Improve accessibility for users with different needs.
* Add keyboard-friendly navigation.
* Improve focus visibility.
* Add a skip-to-content link.
* Use appropriate headings and landmarks.
* Use ARIA attributes where they provide useful context.
* Reduce unnecessary CSS and repeated styles.
* Maintain a lightweight webpage.
* Test the webpage using browser tools.

## Technologies Used

* HTML5
* CSS3
* Semantic HTML
* CSS Media Queries
* Visual Studio Code
* Google Chrome
* Chrome Developer Tools
* Lighthouse

## Accessibility Improvements

Several accessibility improvements were made during this task.

### Semantic HTML

Semantic elements such as `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` were used to clearly define the structure of the webpage.

### Skip Navigation

A skip-to-content link was added so that keyboard users can quickly move to the main content without navigating through every navigation link.

### Navigation Label

The navigation element includes an accessible label:

`aria-label="Main navigation"`

This helps assistive technologies identify the purpose of the navigation area.

### Keyboard Navigation

Links and interactive elements can be accessed using the keyboard. Visible focus styles were also added using `:focus-visible`.

### ARIA Attributes

ARIA attributes were used only where they provide additional context. Decorative elements such as the code symbol and numbering elements use `aria-hidden="true"` so that unnecessary information is not read by screen readers.

### Accessible Link Text

Navigation links and buttons use clear text that describes their purpose.

## Performance Improvements

The webpage was kept lightweight by avoiding unnecessary external libraries, frameworks, and large resources.

The CSS was organized into reusable sections and unnecessary duplication was reduced.

The webpage uses a simple HTML structure and does not depend on external JavaScript libraries.

Responsive CSS rules were grouped into clear media-query sections to keep the stylesheet organized.

## Responsive Design

The webpage remains responsive on different screen sizes.

The layout uses:

* Flexbox
* CSS Grid
* Flexible widths
* `clamp()` for responsive typography
* CSS media queries

The webpage was tested on desktop, tablet, and mobile viewport sizes.

## Testing

The webpage was tested using Google Chrome and Chrome Developer Tools.

Lighthouse can be used to check:

* Performance
* Accessibility
* Best Practices
* SEO

Keyboard navigation was also tested by moving through links and interactive elements using the Tab key.

## Project Structure

```text
YuvaIntern_Week4_Performance_Accessibility/
│
├── index.html
├── style.css
├── README.md
│
└── screenshots/
    ├── desktop.png
    ├── lighthouse.png
    └── accessibility.png
```

## Challenges

One of the main challenges was improving accessibility without changing the overall design of the webpage.

Another challenge was identifying which HTML elements should be semantic and where accessibility attributes would actually be useful.

I also had to make sure that changes to the CSS did not negatively affect the responsive layout developed in the previous task.

## Problem-Solving Approach

I first reviewed the existing webpage structure and identified areas that could be improved.

I then replaced generic structures with semantic HTML elements where appropriate.

After that, accessibility features such as skip navigation, visible focus states, navigation labels, and appropriate ARIA attributes were added.

The CSS was also reviewed to reduce unnecessary repetition and keep the stylesheet organized.

Finally, the webpage was tested using Chrome Developer Tools and Lighthouse.

## Learning Outcomes

This task helped me understand that frontend development is not only about visual design.

I learned that websites should also be accessible, lightweight, and easy to navigate.

Through this task, I gained practical knowledge of:

* Semantic HTML
* Accessibility
* ARIA attributes
* Keyboard navigation
* Focus states
* Skip links
* CSS optimization
* Responsive CSS
* Lighthouse testing
* Basic performance optimization

## Conclusion

The Week 4 task helped me improve the WebCraft webpage by focusing on accessibility, performance, semantic structure, and clean CSS.

The final webpage uses semantic HTML, keyboard-friendly navigation, visible focus indicators, responsive layouts, and a lightweight implementation.

This task improved my understanding of how frontend developers can create websites that are not only visually appealing but also usable and accessible to a wider range of users.

## Author

**Akshat Kumar Choudhary**

B.Tech – Computer Science and Engineering
IILM University Greater Noida
