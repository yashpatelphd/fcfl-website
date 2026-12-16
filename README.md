# Futuristic Cyber Forensics Lab (FCFL) website

One-page website for the Futuristic Cyber Forensics Lab, National Forensic
Sciences University, Gandhinagar, funded under ISEA Phase-III, MeitY.

Plain **HTML, CSS and JavaScript**. No frameworks, no database, no build step.

---

## Run it on Ubuntu 24.04

```bash
unzip fcfl-website.zip
cd fcfl-website
chmod +x run.sh
./run.sh
```

The site opens at **http://localhost:8000**. Press `Ctrl+C` in the terminal to
stop it. If port 8000 is busy, run `./run.sh 8080`.

You can also just double-click `index.html` to open it in Firefox or Chrome.

---

## Folder structure

```
fcfl-website/
├── index.html              all page content (you will edit this most)
├── css/style.css           colours, fonts, layout
├── js/main.js              menu, activity filters, publication search,
│                           BibTeX copy, contact form, dot-wave animation
├── run.sh                  starts a local server (Ubuntu)
└── assets/img/
    ├── fcfl-logo.png       lab logo, navy + gold text (header, light background)
    ├── fcfl-logo-dark.png  lab logo, white + gold text (footer, navy background)
    ├── fcfl-logo-gold.png  lab logo, all-gold text (spare, not used on the page)
    ├── favicon.png         browser tab icon (NFSU crest)
    ├── logo-nfsu.png       NFSU logo with name (top section, under the buttons)
    ├── logo-nfsu-crest.png NFSU crest (footer)
    ├── logo-mha.png        Ministry of Home Affairs
    ├── logo-meity.png      Ministry of Electronics and Information Technology
    ├── logo-isea.png       ISEA
    └── team/               put team photos here
```

---

## Editing the content

Each section of `index.html` begins with a comment block, for example:

```html
<!-- ===================================================================
     ACTIVITIES
     Each event: data-filter-value = bootcamp | hackathon | internship | workshop | talk | awareness
     =================================================================== -->
```

Search for the section name and replace everything in `[square brackets]`.
To add an item, copy an existing block and change the text.

| Section        | How it works |
|----------------|--------------|
| Home (hero)    | The university name as the large title ("Gandhinagar" in red), then under a gold bar the lab name and the tagline ("Every Device Is a Witness", in `<p class="hero-tag">`), two buttons, the white logo panel (Hosted at: MHA, NFSU; Funded by: MeitY, ISEA) and the three "Latest from the lab" items. On phones the buttons sit side by side (one above the other on very narrow phones), the logos sit in two columns and the "Latest" box is hidden, because the same events are listed under Activities |
| About          | Heading on the left and one paragraph describing the lab on the right (in `<p class="lead">`); they stack on phones |
| Research areas | Two grouped lists: Emerging Technology Security & Forensics (Robotics, Metaverse, Physical AI, Vehicles & Drones, Cyber-Physical Systems, Internet of Things) and Core Digital Forensics (Memory, Malware Analysis, Storage, File System). Copy an `<li>` in a list to add an area |
| Team           | Current members are portrait cards, four per row: Principal Investigator, Postdoctoral Researcher, then Research Assistants. When a Research Assistant joins, replace the dashed "Position open" card with the ready-made card in the comment above the list. Alumni are small cards (initials, name, position tag, duration), newest first; copy an `<li class="alc">` to add someone |
| Publications   | One `<li class="pub" data-type="journal">` per paper, inside the right year, newest first. Types: `journal`, `conference`, `article` (magazine articles), `chapter`, `patent`, `dataset` (each has its own colour). A type's filter button only shows once a paper of that type is listed. Bold (`<b>...</b>`) only lab members: PI, postdocs and research assistants. Accepted papers not yet presented end with "to appear". The BibTeX block is optional |
| Facilities     | Six facilities, each one `<li class="facility">` with an icon, a name and one line |
| Activities     | Six activity types (students first, then academic events, then outreach), then the **Recent & Upcoming** table (Date, Event, Type, Venue, Status), newest first. To add an activity, copy a `<tr>` inside `<tbody id="event-list">`; the comment above the table explains each part. Set `data-filter-value` and the `ev-type-…` class to `bootcamp`, `hackathon`, `internship`, `workshop` (also FDP / FUP and short-term courses), `talk` (expert lectures and sessions) or `awareness`; each has its own colour and filter button. The text inside the type label can be more specific, for example "FDP / FUP" or "Expert Lecture". Write dates as `22 Aug 2026`, `10-14 Dec 2026` or `28 Jul - 1 Aug 2026`, with `datetime` set to the first day. In the Status column use `<span class="ev-status ev-status-up">Upcoming</span>` until the activity is over, then `<span class="ev-status">Completed</span>`. Only 3 rows show until **View all** is pressed; change `data-limit="3"` on the `<tbody>` to show more |
| Contact        | Address (Futuristic Cyber Forensics Lab, 2nd Floor, IFS Building), email pi_isea3@nfsu.ac.in, office hours in IST (GMT+5:30), map and the enquiry form (every field required, marked with a red *) |
| Footer         | Links, social media URLs (replace `href="#"`), partner logos, copyright. On phones the footer is centred and the copyright line drops "All rights reserved." so it stays on one line |

### Team photos

Save a square photo (about 400 × 400 px) in `assets/img/team/`, then replace

```html
<span class="avatar" aria-hidden="true">RS</span>
```

with

```html
<img class="avatar" src="assets/img/team/firstname-lastname.jpg" alt="">
```


### Logo

The header uses `fcfl-logo.png` (navy and gold text, for the white header) and
the footer uses `fcfl-logo-dark.png` (white and gold text, for the navy footer).
In `fcfl-logo-dark.png` the NFSU motto under the crest is white so it shows on
the navy footer. To update the logo, replace those files and keep the same names.

### Partner logos

The MHA, NFSU, MeitY and ISEA logos appear in two places: the white panel
under the buttons in the top section, and the white panel in the footer. To swap one, replace the
file in `assets/img/` and keep the same name. The MHA and MeitY files were
converted to black ink on a transparent background so they sit cleanly on
any light colour.

### Colours and fonts

The site uses a light theme built from the NFSU colours in the lab logo. All
colours are at the top of `css/style.css` under `:root`:

| Token | Colour | Used for |
|-------|--------|----------|
| `--nfsu-navy` | #322B6A | headings, menu, buttons, links, icons |
| `--nfsu-navy-dark` | #221C4F | footer, button hover, code blocks |
| `--nfsu-gold` | #D6B45A | accents: active menu underline, section bars, card top edges, footer headings |
| `--nfsu-gold-ink` | #85651A | small gold text on white |
| `--nfsu-red` | #C02222 | "Gandhinagar" in the cover title, "Upcoming" status tag, link hover |
| `--ink` / `--slate` | #1D1A3B / #5A5774 | body text / secondary text |
| `--paper` | #F6F5FA | alternate section background |

The dot-wave colours are set in `WAVE_SETTINGS` in `js/main.js`
(`from` = far rows, `to` = near rows).

Fonts are **Exo 2** (headings, matches the logo) and **Source Serif 4**
(reading text), loaded from Google Fonts. Without internet the site falls back
to the fonts installed on the computer, and the layout still works.

### Contact form

The form checks that every field is filled in (name, email, organisation,
nature of enquiry and message), then opens the visitor's own email app with the enquiry filled in,
so it works on any server with no setup. It sends to the address in
`data-mailto="pi_isea3@nfsu.ac.in"` on the `<form>`. The "Nature of Enquiry"
options are in the `<select id="cf-topic">` list; keep the first
"Select an Option" line, which makes visitors choose one.

To receive messages directly instead, use a form service (such as Formspree)
or your own backend: add `action="..." method="POST"` to the `<form>`, remove
`novalidate`, and delete the `initContactForm();` line at the end of `js/main.js`.

### Dot-wave animation

The animated dots in the top section (hero) and the footer are drawn by
`DotWave` in `js/main.js`. Change their shape and colours in `WAVE_SETTINGS`.
For the hero, `gapX` and `gapY` set the space between dots in pixels, so the
wave keeps the same look on phones and desktops; it sits as a band along the
bottom of the cover (`.hero-wave` height in `css/style.css`). They pause
when off screen and stay still for visitors who turn on "reduce motion" in their system settings.
To remove one, delete its `<canvas class="dotwave">` line in `index.html`.

---

## Publish on a server (Ubuntu 24.04)

### Apache

```bash
sudo apt update && sudo apt install -y apache2
sudo mkdir -p /var/www/fcfl
sudo cp -r ~/fcfl-website/* /var/www/fcfl/
sudo chown -R www-data:www-data /var/www/fcfl
```

Point `DocumentRoot` in `/etc/apache2/sites-available/000-default.conf` to
`/var/www/fcfl`, then `sudo systemctl reload apache2`.

### Nginx

```bash
sudo apt update && sudo apt install -y nginx
sudo cp -r ~/fcfl-website/* /var/www/html/
sudo systemctl reload nginx
```

### GitHub Pages

Put the contents of the `fcfl-website` folder (with `index.html` at the top
level) in your repository, push it, then open the repository on GitHub and go
to **Settings → Pages**. Under **Build and deployment** choose
**Deploy from a branch**, pick your branch (for example `main`) and the
`/ (root)` folder, and save. After a minute the site is live at
`https://<your-username>.github.io/<repository-name>/`.

### University web server

Upload the whole folder, keeping `css`, `js` and `assets` next to
`index.html`, to the location the IT team gives you, for example
`https://nfsu.ac.in/fcfl/`.

---

## Before going live

- [ ] Replace every `[square bracket]` placeholder (events, publications, "Latest from the lab")
- [ ] Add the lab's social media links in the footer, or delete the icons you don't need
- [ ] Point "Tools and datasets", "Privacy Policy" and "Terms of Use" in the footer to real pages, or remove them
- [ ] When an event finishes, change its Status from Upcoming to Completed
- [ ] Confirm the funding acknowledgement wording and logo use with your project office
