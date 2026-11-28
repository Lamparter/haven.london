# [`haven.london`](https://haven.london)

*Haven London is a free high school hackathon in London for teens aged 13-18.*

This is the website for Haven London, a high school hackathon for teens on Saturday 14 November 2026 at Ada, The National College for Digital Skills in Victoria, London.
**Haven London had 150+ attendees and was a huge success, with a 90% ship rate!**

The website is an Astro site with custom theming inspired by the [Haven HQ](https://haven.hackclub.com) website.
It is a single page, with multiple sections: the landing, an explanation of the event, a departure board-inspired schedule, a section explaining how to get to the venue, a past events section (with pictures), a team/sponsors list and an FAQ section.
This website serves as a custom replacement for the default Haven satellite website (e.g. [haven.hackclub.com/cambridge](https://haven.hackclub.com/cambridge)).

---

While the website was created for Haven London, it can be reused: nothing in the website should be hard-coded and information (such as SEO data, images, event name, schedule, FAQ, etc.) is populated entirely from [event.ts](https://github.com/Lamparter/haven.london/blob/main/src/data/event.ts). 
The website is also optimised for SEO, with support for [the Open Graph protocol](https://ogp.me/) and Google Search Console, as well as an auto-generated sitemap, llms.txt and robots.txt files.
The site images are compressed as WebP (there is a PowerShell script for this in the root directory) to reduce the page load.

The website is purely static and the following commands detail how to set it up, with pnpm:

| Command                | Action                                           |
| :--------------------- | :----------------------------------------------- |
| `pnpm install`         | Installs dependencies                            |
| `pnpm dev`             | Starts local dev server at `localhost:4321`      |
| `pnpm build`           | Build your production site to `./dist/`          |
| `pnpm preview`         | Preview your build locally, before deploying     |
| `pnpm astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `pnpm astro -- --help` | Get help using the Astro CLI                     |

The website is hosted on nginx at [haven.london](https://haven.london).
It is complemented by a hosted [HCA Passport](https://passport.haven.london) instance, a [Telecast](https://telecast.haven.london) instance, a [submission gallery](https://gallery.haven.london/) and an [Immich](https://photos.haven.london) instance.
*And, in case you were wondering: yes, this website is partially clanker-generated. I'm sorry.*

---

<a href="https://haven.london">
  <img alt="Hack Club Haven London: a free high school hackathon in London on 14 November 2026" src="https://raw.githubusercontent.com/Lamparter/haven.london/refs/heads/main/public/images/og-image.jpg" />
</a>