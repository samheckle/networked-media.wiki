Projects are due at the start of class on the date assigned on the list below.

You may turn in a project up to one week late, for a one letter grade deduction off the project grade. Work that is more than one week late will not be accepted, meaning an automatic F on that project. If you are absent, you are still expected to turn in projects online by the deadline.

**You can turn in your project by adding a link to it in [this spreadsheet](https://docs.google.com/spreadsheets/d/1b5wyqSqM6RT3UaohVex0EmtGzEbuEe7pPmLKwL871ss/edit#gid=0).**

***

# Project #1 
**due Session #4 02/02/23**

Using HTML and CSS, create a hypertext narrative which reveals something about yourself, or about an experience you’ve had. Think about narrative structures hypertext allows you to create (e.g. branching narrative, looping narrative,) and try to understand how they can best serve the story you are trying to tell. You are allowed to use words and images.

Keep styling to a minimum – don’t go beyond background & foreground colors, and maybe font size – in order to keep your focus on the storytelling and interaction. Use the `<br/>` and `<hr/>` tags, or the `&nbsp;` entity to control spacing in your piece. 

Within this minimal styling, make give some thought to how color, scale, spacing and the relationship between words and images shape the experience of navigating your website. Also consider the other affordances offered by the browser: maybe the HTML page name or address bar are part of your work, or maybe the work requires to be seen in a browser window of a certain size.

### Deliverables
Session #4 02/02/23: You will turn in a website, hosted on your Digital Ocean droplet. Your starting page should be called `index.html`, and all other pages should be reachable (or not :) ) from it via hyperlinks.

**Some Inspiration**
* Larissa Pham, [Poem Club](https://lrsphm.github.io/poem-club/)
* Nicky Case, [Anxiety Demo](https://ncase.me/anxiety-demo/)
* Everest Pipkin, [Gift Game](https://gift-game.neocities.org/)

***

# Project #2
**due Session #7 02/14/23**

Using HTML, CSS and Javascript, create a clock that lives in the web browser. It should only have one HTML page, but other than that there is no specific requirement on its exact format or inner workings. All it should do is mark the passing of time in a way that is meaningful to you.

Some aspects to consider when conceptualizing this project are the time scale of your clock (e.g. time of day vs geological era,) the “materials” you are using to make it come to life (numbers / words / emojis / images / pure color, and so on,) whether your clock talks about “absolute time” or has a point of reference, and the overall design of the piece (does it reference a real clock? or is it more abstract? how do typography, color, spacing, and the relationships between elements contribute to your overall idea?). Don’t feel constrained by these categories, they are just meant to help you get started.

### Deliverables

Session #5 02/07/23: Come up with a concept for your project and post it on your blog / Google Doc / etc. Include a short description of what you will make, one or two sketches (hand-drawn is fine, but feel free to use digital tools if you prefer) and a few references or relevant projects. 

Session #7 02/14/23: The project is due, as a website hosted on your Digital Ocean server. The site should be hosted in the public directory of your web server, under a folder called clock. The main HTML page of your clock should be called index.html (its filesystem path will be your_webserver/public/clock/index.html and it will be accessible online at http://your-ip/clock.)

**Some Inspiration**
* Fruitful School, [Emoji Clock](https://web.archive.org/web/20201126185008/http://www.fruitful.school/blog/2019-12-23.html)
* Jacopo Colo, [Hex Clock](https://www.jacopocolo.com/hexclock/)
* Christian Marclay, [The Clock](https://www.youtube.com/watch?v=BoDMEixJYpE)

***

# Project #3
**due Session #7 02/14/23**

This is a straightforward project: choose a community you care about and build a website for it. If it helps, you can look at this assignment as your first professional web development gig: your chosen community is a client who has commissioned you to design and develop a public-facing website; specifically, a website that is in line with their ethos and values.

Your chosen community can be real (an NYU student organization, your 5th grade summer camp, a community brought together by a shared passion for X, etc.). fictional (the group of all your childhood imaginary friends, etc.) or anywhere in between (the plants in your apartment, the bacteria that makes up your microbiome, etc.)

**There is one technical requirement your project needs to fulfill: your website should feature user generated content (meaning that you’ll need to store some data on your server.)**

Make sure you are clear on who the audience for your website is (e.g. members of the community vs outsiders,) and that your design caters to your selected audiences, while staying truthful to the nature of the community. At the same time, make sure to consider the *content* of the website. Does your community have a manifesto? A list of members? A schedule? And is the content coming from a different website of the same community? Are you writing it? Does an AI write it? Are the users creating most of it?

The entire project is due on March 7th (midterms week,) but the work will be split up as detailed in the deliverables section below.

### Deliverables:

Session #10 02/23/23: Choose the community you want to focus on, and come up with a design for the website you want to build. A common structure is to have a header, a footer, a landing page and a few content pages, but don’t feel constrained by this. Use a digital tool to create your **site map** and **wireframes** (Figma, Google Slides, Canva, Miro, etc.) Begin working on the visual design of the site as well.
    
Session #13 03/07/23: The project is due, as a website hosted on your Digital Ocean server. The site should be hosted in the `public` directory of your web server, under a folder called `community`. The main HTML page of your site should be called `index.html` (its filesystem path will be `your_webserver/public/community/index.html` and it will be accessible online at `http://your-ip/community`.)

**Some Inspiration:**

- Laurel Schwulst, [All of my friends at once](https://allmyfriendsatonce.com/)
- [School for Poetic Computation](https://sfpc.study/)
- [HTML Energy](http://html.energy/home.html)
- [Friends With Benefits](https://www.fwb.help/)
- [learningtoloveyoumore.com](http://www.learningtoloveyoumore.com/)

**Some Design Inspiration**

- [Brutalist Websites](https://brutalistwebsites.com/)
- [hoverstat.es](https://www.hoverstat.es/)
- [hallointer.net](https://hallointer.net/)
- [linci.co’s Design Bookmarks](https://bookmarks.linci.co/)

***

# Project #4
**due Session #19 04/04/23**

This is the only exclusively technical assignment in this class, meant for you to get more comfortable with server-side programming and using a database. It consists of two parts.

### Part 1: LOW-TECH Magazine Website (due Monday, March 28th)

Take the [[starter code](https://drive.google.com/file/d/1x4XA7L5roHv8cQN6ZwDdiT1xIs4UPMHu/view?usp=sharing)](https://drive.google.com/file/d/1x4XA7L5roHv8cQN6ZwDdiT1xIs4UPMHu/view?usp=sharing) we used in our class workshop on Monday, March 21st as a template, and add a server to the project, in order to make the user interaction & data management functional. We had already started doing that in our class workshop, you just have to finish it by next Monday. Specifically, your own LOW-TECH Magazine Website should have the following functionality:

- an index page (located at `/`) which displays a featured article, as well as a grid of other articles. The `ejs` template is provided in the starter code.
- an article submission page (located at `/submit`), which allows users to submit new content to the website. The `ejs` template is provided in the starter code.
    - each article submission form contains the following fields: `title`, `summary`, `article body`, `is this article featured?`, as well as an `image`. Using your node server and the provided `ejs` templates, you will need to make sure to use all these fields in deciding how to display the articles on the website’s home page.
- individual article pages for each article, located at `/article/article-id`. The `ejs` template for an article page is provided in the starter code.
    - You will need to use route parameters in order to implement this page. Check out the `Route parameters` section of the [[Express routes documentation](https://expressjs.com/en/guide/routing.html)](https://expressjs.com/en/guide/routing.html).
    

Upload and run your server onto your Digital Ocean droplet. Make sure to run it on a different port from your midterm project (remember, only one process can run on a port!) Add your link in the [[Project Submission spreadsheet](https://docs.google.com/spreadsheets/d/1Eg17muBAEi13CemHWb_s1Ah6Mcn6MXemjlK8vASCAWM/edit#gid=0)](https://docs.google.com/spreadsheets/d/1Eg17muBAEi13CemHWb_s1Ah6Mcn6MXemjlK8vASCAWM/edit#gid=0).

### Part 2: Permanent Storage (due Monday, April 4th)

This assignment is all about getting comfortable with databases. You have two options:

1. Continue developing your LOW-TECH Magazine website, by replacing the currently implemented in-memory storage with an `nedb` database.
2. Continue developing your Midterm project website, by replacing the currently implemented in-memory storage with an `nedb` database.

---

# Project #5
**due Session #27 05/02/23**

For your final project, you will design and build a website starting from *one* of the following four prompts:

- a website that evolves over time;
- a website that is different for every one of its visitors;
- a website that is a gift to someone you care about;
- a website that is a garden;

These are broad prompts meant to get you started, and can be interpreted as literally or abstractly as you see fit. As usual, you are encouraged to bring your own design and artistic interests into this project. Regardless of which prompt you end up choosing, your website should take advantage of the fact that it lives in a networked environment, and should use the web browser’s affordances in meaningful ways to convey your concept. In a 1997 interview, Olia Lialina said “*If something is in the net, it should speak in net.language.”* Follow her advice — be medium specific with your projects.

You can work in teams of two if you prefer, as long as you let me know by Friday, April 15th,

Deliverables:

Session #22 04/13/23: Choose your starting prompt, and come up with a concept for your website. Do your research as well, for both concept and visual style: other websites, pieces of art, zines, posters, books, installations, etc.
    
Session #24 04/20/23: Come up with a design for your website. Use a digital tool or pen and paper to create your **site map** and **wireframes.** Use a digital tool (Figma, Google Slides, Canva, Miro, etc.) to turn your wireframes into higher fidelity visual designs for your site. You should design each page your website will have, in order to fully focus on the implementation over the following weeks.
    
Session #27 05/02/23: The project is due, as a website hosted on your Digital Ocean server. We will have our in-class final presentations on *Wednesday, May 4th* and *Monday, May 9th*. *Students who presented their midterms during the first session (on Monday, March 7th) get priority in choosing their preferred date for the final presentation.*
    

---
