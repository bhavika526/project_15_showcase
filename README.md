A showcase page that lists my completed SkillPilots projects. Every project has a screenshot, a short description, and links to the live demo and the code. The page uses the same light and dark theme (CSS variables) as my earlier theme switcher project.

Live site: https://bhavika526.github.io/project-showcase/

(If your repository has a different name, the address is https://bhavika526.github.io/REPOSITORY-NAME/.)

Task Steps
Step	Where it is done
1. Create a grid layout to display project cards	.cards in style.css uses CSS Grid: 1 column on phones, 2 on tablets, and 3 on desktops
2. Include project title, brief description, screenshot image, and link	Each <li class="card"> in index.html has an <h3> title, a description, a screenshot <img> with alt text, and Live demo and View code links
3. Style the page consistently with the theme created earlier	The CSS variables (--bg, --surface, --text, --muted, --border, --primary) and the light and dark switch are the same as in the theme switcher project, with the gold accent from my portfolio
Project Structure
project-showcase/
├── index.html
├── style.css
├── script.js
├── screenshots/
│   ├── css-grid-portfolio.jpg
│   ├── registration-form.jpg
│   ├── image-gallery.jpg
│   ├── animated-landing.jpg
│   ├── cgi-greeting.jpg
│   ├── multistep-signup.jpg
│   ├── theme-switcher.jpg
│   ├── about-us.jpg
│   ├── production-portfolio.jpg
│   └── accessible-portfolio.jpg
└── README.md
Projects Listed
Project	What it shows
CSS Grid Portfolio Page	Page layout with CSS Grid, and a footer added on a Git feature branch
Registration Form	A styled form with HTML5 validation
Responsive Image Gallery	picture and srcset for different screen sizes
Animated Landing Page	CSS keyframes for a fade-in and slide-up hero
C++ CGI Greeting	A C++ CGI program that answers a form (needs an Apache server, so it has no online demo)
Multi-Step Sign-Up	A Flexbox form with Next and Back buttons and no JavaScript
Light and Dark Theme Switcher	CSS variables and a hidden checkbox
About Us Page	Responsive video and map iframes
Production-Ready Portfolio	Minified files and cache-control meta tags
Accessible Portfolio	Alt text, color contrast, and ARIA roles
Features
Responsive grid of project cards
Light and dark theme with a switch (the choice changes the whole page through CSS variables)
Screenshots with descriptive alt text
Links open in a new tab, and each link has a clear name for screen readers
All text meets WCAG AA contrast in both themes
Keyboard focus outlines and a skip link
How to Add Another Project
Save a screenshot (about 640 x 400 pixels) in the screenshots folder.
In index.html, copy one whole <li class="card"> ... </li> block and paste it after the last card.
Change the screenshot file name and alt text, the title, the description, the tags, and the two links.
How to Run
Download or clone this repository.
Keep index.html, style.css, script.js, and the screenshots folder together.
Open index.html in any web browser.
Technologies Used
HTML5
CSS3 (CSS variables, Grid, Flexbox, media queries)
JavaScript (only for the theme switch)
