# jeremiah.fyi

This repo is the GitHub Pages user site for the `andermiah` account. It is served at https://jeremiah.fyi.

## Domain

- The `CNAME` file sets the custom domain. If you remove or change it, the site moves or goes down.
- The custom domain also covers every project site in the account. `linkin` and `echo` are served at `jeremiah.fyi/linkin/` and `jeremiah.fyi/echo/`. A URL change here also changes URLs in those repos.
- DNS is in Cloudflare with the proxy off (grey cloud). GitHub issues the HTTPS certificate, and it can do that only when the proxy is off.
- Enforce HTTPS is a separate setting in each Pages repo. A new project site needs it turned on in its own repo settings.

## Resume

- `Jeremiah-Anderson-Resume.pdf` is a copy of `~/code/resume/template/Jeremiah_Anderson_Resume.pdf`. Do not edit the PDF here. Change `resume.html` in that folder, render it again, then copy the PDF here.
