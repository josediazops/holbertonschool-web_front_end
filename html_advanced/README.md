# Advanced HTML

## Description

A hands-on introduction to building complete, semantic HTML5 pages. This project demonstrates how to organize content, use HTML elements correctly, add multimedia and external content, and validate the resulting web pages.

The project is built around a fictional digital agency called **Techium**. Two final pages come out of it: a homepage (`index.html`) and a style guide (`styleguide.html`).

## Objectives

- Follow the standard guidelines for writing HTML.
- Create the basic structure of an HTML5 document.
- Use semantic HTML elements to organize a web page.
- Choose between `div` and `span` based on the content and layout needs.
- Understand the semantic purpose of `header`, `main`, `footer`, `article`, `nav`, `section`, and `aside`.
- Use headings correctly and maintain their hierarchical order.
- Create ordered, unordered, and description lists.
- Understand the differences between SVG, GIF, PNG, and JPG media formats.
- Structure data with HTML tables.
- Add images, inline SVG icons, and a logo to a page.
- Embed video in a web page.
- Embed audio in a web page.
- Embed external content such as an iframe.
- Structure an HTML page correctly.

## Requirements

- Write W3C-compliant code.
- Validate the code with the W3C Validator.
- Some later tasks (for example the pages with inline SVG icons and the style guide with multimedia) are not required to pass the validator.

## How to use

### 1. What you need

- A web browser (Chrome, Firefox, Edge, or Safari).
- A code editor such as VS Code (optional, only needed to read or edit the code).
- An internet connection. The video, audio, and iframe examples load from external servers.

No installation, build step, or server is required. These are plain HTML files.

### 2. Get the project

```bash
git clone https://github.com/josediazops/holbertonschool-web_front_end.git
cd holbertonschool-web_front_end/html_advanced
```

### 3. Open a page in the browser

Pick whichever method suits you:

- **File Explorer / Finder:** double-click an `.html` file.
- **Terminal on Linux:** `xdg-open index.html`
- **Terminal on macOS:** `open index.html`
- **Terminal on WSL (Windows):** `explorer.exe index.html`
- **VS Code:** right-click the file, choose **Copy Path**, and paste it into the browser's address bar, or use the Live Server extension and choose **Open with Live Server**.

Start with the two final pages:

| Open this | To see |
| --- | --- |
| `index.html` | The finished Techium homepage with logo, section images, and social icons. |
| `styleguide.html` | The finished style guide, including the video, audio, and iframe examples. |

### 4. Keep the files together

The pages use relative paths, so the folder layout matters. Keep these next to the HTML files:

```
html_advanced/
├── index.html
├── styleguide.html
├── logo-black.png
├── favicon.ico
├── favicon.png
├── images/
│   ├── pic-work-01.jpg ... pic-work-03.jpg
│   ├── pic-about-us.jpg
│   ├── pic-blog-01.jpg ... pic-blog-03.jpg
│   └── pic-person-01.jpg ... pic-person-03.jpg
└── ... (the numbered task files)
```

If you move an HTML file somewhere else without these, the images and the logo will show as broken.

### 5. Validate a page

1. Go to <https://validator.w3.org/>.
2. Choose **Validate by File Upload** and select the HTML file, or **Validate by Direct Input** and paste its code.
3. Click **Check** and fix any reported errors.

### 6. Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| Images or logo show a broken icon | The file name in `src` does not match the real file, or the `images/` folder is not next to the HTML file. File names are case-sensitive. |
| Social icons are missing | Open `index.html`, not an earlier file such as `36-index.html`. Only `index.html` has the SVG icons. |
| Video, audio, or iframe does not load | Check your internet connection. These files are hosted externally. |
| Changes do not show in the browser | Save the file (`Ctrl + S`) and refresh the page. |

## Files

| File | Description |
| --- | --- |
| `0-index.html` | A blank HTML5 page with the required document structure. |
| `1-index.html` | Adds the page's `<head>` metadata and `<body>` content within the HTML5 document structure. |
| `2-index.html` | Adds document attributes, a favicon, and key metadata to the HTML5 structure. |
| `3-index.html` | Adds a semantic `<header>`, `<main>`, and `<footer>` layout to the page body. |
| `article.html` | Adds an article and an aside element to the main content area. |
| `5-index.html` | Adds a section element to the main content area. |
| `6-index.html` | Adds an article tag for one self-contained piece of content. |
| `7-index.html` | Adds a navigation tag that groups links to help visitors move around the website. |
| `8-index.html` | Techium homepage, one step in the build-up. |
| `9-index.html` | Techium homepage, one step in the build-up. |
| `10-index.html` | Techium homepage, one step in the build-up. |
| `11-styleguide.html` | Style guide page, one step in the build-up. |
| `12-index.html` | Techium homepage, one step in the build-up. |
| `13-styleguide.html` | Style guide page, one step in the build-up. |
| `14-index.html` | Techium homepage, one step in the build-up. |
| `15-index.html` | Techium homepage, one step in the build-up. |
| `16-index.html` | Techium homepage, one step in the build-up. |
| `17-index.html` | Techium homepage, one step in the build-up. |
| `18-index.html` | Techium homepage, one step in the build-up. |
| `20-index.html` | Techium homepage, one step in the build-up. |
| `21-index.html` | Techium homepage, one step in the build-up. |
| `22-index.html` | Techium homepage, one step in the build-up. |
| `23-index.html` | Techium homepage, one step in the build-up. |
| `24-index.html` | Techium homepage, one step in the build-up. |
| `25-index.html` | Techium homepage, one step in the build-up. |
| `26-styleguide.html` | Style guide page, one step in the build-up. |
| `27-index.html` | Techium homepage, one step in the build-up. |
| `28-styleguide.html` | Style guide page, one step in the build-up. |
| `29-index.html` | Techium homepage, one step in the build-up. |
| `30-styleguide.html` | Style guide page, one step in the build-up. |
| `31-index.html` | The complete Techium homepage with all of its sections. Used as the starting point for the logo task. |
| `32-styleguide.html` | Style guide page, one step in the build-up. |
| `33-styleguide.html` | Style guide page, one step in the build-up. |
| `34-styleguide.html` | Style guide page used as the starting point for the video, audio, and iframe tasks. |
| `about.html` | About page, linked from the homepage ("Learn more about us"). |
| `contact.html` | Contact page, linked from the homepage ("Get in touch"). |
| `latest_news.html` | Latest news page. |
| `35-index.html` | Replaces the text logo with the `logo-black.png` image in the header and adds the logo to the footer. |
| `36-index.html` | Adds images to the Works, About Us, Latest news, and Testimonials sections. |
| `index.html` | **Final homepage.** Replaces the footer social link text with inline SVG icons (Facebook, Twitter, Instagram). |
| `38-styleguide.html` | Adds a Video section with controls, loop, a poster image, and fallback text. |
| `39-styleguide.html` | Adds an Audio section with controls and fallback text. |
| `styleguide.html` | **Final style guide.** Adds an Iframe section with an embedded YouTube video. |
| `logo-black.png` | The Techium logo used in the header and footer. |
| `favicon.ico` | The site favicon (ICO format). |
| `favicon.png` | The site favicon (PNG format). |
| `images/` | The pictures used in the Works, About Us, Latest news, and Testimonials sections. |
| `README.md` | This file. |

Some tasks asked for a specific file name instead of the `N-index.html` pattern (for example `article.html`, `index.html`, and `styleguide.html`), so a few task numbers have no numbered file.

## Author

Jose A. Diaz