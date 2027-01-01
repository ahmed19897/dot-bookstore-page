1.Explain or compare: a static site (HTML and CSS on GitHub Pages, like your lab page) or a full-stack web app (a front end, an API and a database). Which one fits each part of Dot Bookstore’s new site (the About page, the catalogue, the Notify me form), and why?

- static site is a site that lacks interactive components with the client, so the content of the site doesn't differ from one user to the other while a full-stack/dynamic site servers content based on the who the client is so it is more interactive. For our case a full-stack site is a better fit because then we can make the site interactive to the clients which will help us develope the features that will help our bussiness

2.Spot the problem: a Lighthouse run (Mobile) on the old site gives Performance 38 (Largest Contentful Paint 7.8 s, a 2.4 MB hero photo), Accessibility 72 (light grey text on white; book covers with no alt text), Best Practices 75 (the page loads over http://) and SEO 80 (no meta description). Pick the three most important problems, say who each one hurts, and how you would fix it.

- the Performance is the biggest issue with 7.8 s to load , so we can comppress the image to see if we can slash the LCP in half.
- the accessability comes in as the second in prioriy, so we might need a different color pallette as well as to ad alt text to improve accessability .
- the SEO comes in as the last priority as we need to add meta data where needed to improve our SEO score above 90

3.Plan: what would the team build first, second and third, and why in that order? Say how the team uses Git and GitHub (branches, pull requests and reviews) so that several developers can work on the site without losing each other’s work.

- As there are a lot of components that needs to be refactored. I would suggest starting with the backend ERD and DB design, HTTP API design, with the back end implmentation then we can create the Figma for the new front end with the new HTML and CSS which wraps up the front end.

# Dot Bookstore: Website Overhaul Proposal
Author: Ahmed Osama · Group 1 · 1/1/2027
## 1. Today’s site what it has, and 3 problems from your audit
## 2. Lighthouse audit a table: category · score · top finding · fix
## 3. Goals 3 measurable goals, e.g. “Performance 90+ on Mobile”
## 4. Proposed site pages and features: static or full-stack, and why
## 5. Tools e.g. HTML/CSS, JavaScript, an API, a database, GitHub Pages
## 6. Plan phases 1, 2, 3 with what ships in each
## 7. How we work branches, pull requests, reviews, who merges
## 8. Risks 2 risks and what you would do about each
## Part A answers your answers to questions 1, 2 and 3