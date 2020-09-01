# **Status Report for W10**
**Reporting Period:**
08/25/2020 - 08/31/2020


***


## Project: Online Coloring Book
**Project Client:**
Phil Sinatra

**Project Manager:**
Hunter Hampton

**Team members:**
Ahmed Nassar, Melissa Gabriele, Victoria Stauffer

***

### Accomplishments

**Completed during this period**

* Overhauled UI, separated home page by templates vs. user created, new font, colors, UI structure.
* Scrapped the plans for search, didn't seem necessary/useful as artwork was limited, also not optimal.
* Using a non-native color picker, the HTML type is not supported on Safari.
* Optimized user created, max of 100 pieces here, auto-deletes files w/o matching records.
* Head.php & Footer.php now used to optimize HTML structure and empty all variables.
* Fixed undo button, works exactly as expected.
* Created extra color swatch reflecting the color picker color.
* Cleaned up repo & .gitignore.

**NOT Completed during this period**
* Babel for IE JS support, IE is no longer officially supported, so we may not need this.

**Planned for next reporting period**

| Task                                       | Details                                                         |
|--------------------------------------------|-----------------------------------------------------------------|
| Update app setup                           | Change SQL to create and replace (if already exists) entire DB  |
| Add artist credit alongside Doodler credit |                                                                 |
| Deconstruct Gulp for the HTML              | Since this project is all .php files, this doesn't help         |
| Re-config gulp for CSS & JS to stop duping | Normalizer is being piped in, main.js gets duplicated in        |
| Update buttons and labels                  | Buttons can be misconstrued, need labels, move for better reach |
| Add a CSS source map                       | Makes dev process easier                                        |

***

### Project Status
On schedule.