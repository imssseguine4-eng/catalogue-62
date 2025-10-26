# cataloguethisweek.com - Static Blog

## Description

This is a clean, responsive, and SEO-friendly static blog built with pure HTML and CSS. The blog serves as a content hub for the main website, [cataloguethisweek.com](https://cataloguethisweek.com/), providing shopping tips, savings strategies, and in-depth guides related to supermarket weekly ads from around the world.

The project is designed to be lightweight, fast, and easy to maintain, with no reliance on JavaScript or external frameworks.

## Features

-   **Fully Responsive:** Mobile-first design that looks great on all devices.
-   **Minimalist & Clean:** A modern, uncluttered design that focuses on content readability.
-   **SEO Optimized:** Uses semantic HTML tags (`<article>`, `<nav>`, `<aside>`), proper heading structure, and meta tags for each page to ensure good search engine visibility.
-   **Pure HTML & CSS:** No JavaScript, ensuring fast load times and simplicity.
-   **Consistent UI:** A unified navigation, layout, and footer across all pages.

## File Structure

-   `index.html`: The main homepage of the blog.
-   `styles.css`: A single CSS file containing all styles for the entire website.
-   `offers.html`: A sub-page that gives an overview of offers available on the main site.
-   `about.html`: A sub-page describing the mission of cataloguethisweek.com.
-   `contact.html`: A sub-page with contact information.
-   `*.html` (e.g., `us-aldi-ad.html`): Individual article pages. Each page is a self-contained HTML file.

## How to Add a New Article

1.  **Create a New HTML File:** Copy an existing article file (e.g., `us-aldi-ad.html`) to use as a template. Name it descriptively (e.g., `country-store-topic.html`).
2.  **Update Metadata:** Change the `<title>`, `<meta name="description">`, and `<meta name="keywords">` in the `<head>` section to match the new article's content.
3.  **Update Article Header:** Change the `<h1>` title and the `.article-meta` paragraph (publish date, category link).
4.  **Write Content:** Replace the content within the `.article-content` div with your new article. Use `<h2>`, `<h3>`, `<p>`, `<ul>`, and `<ol>` tags for structure.
5.  **Update CTA:** Change the link and text in the `.cta-section` to point to the relevant page on cataloguethisweek.com.
6.  **Update Sidebars:** To improve internal linking, open all other article pages and add a link to your new article in the "Related Articles" widget in the sidebar (`<aside>`).
7.  **Link from Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the `.articles-grid` section, linking to your new HTML file.
