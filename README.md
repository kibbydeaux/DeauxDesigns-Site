# Deaux Designs website

The website for Deaux Designs: website design, branding and graphic design.
*Your Vision. Our Design.*

## What's in here

```
index.html              The whole website (one page)
assets/images/          Logo, menu icon and portfolio screenshots
README.md               This file
```

There's nothing to install or build. It's plain HTML and CSS, and fonts load from Google Fonts.

## Put it online with GitHub Pages

1. Create a new repository on GitHub (for example `deaux-designs`).
2. Upload everything in this folder (`index.html`, the `assets` folder and this README) to the repository's main branch.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**.
5. After a minute or two, your site is live at `https://YOUR-USERNAME.github.io/deaux-designs/`.

### Using your own domain (optional)

If you buy a domain such as `deauxdesigns.com`:

1. In **Settings → Pages**, type the domain under **Custom domain** and save. GitHub adds a `CNAME` file for you.
2. At your domain provider, point the domain to GitHub Pages using the DNS records listed in GitHub's "Managing a custom domain" guide.
3. Back in **Settings → Pages**, tick **Enforce HTTPS** once it becomes available.

## The contact form

The form sends inquiries to **deauxdesigns@gmail.com** through [FormSubmit](https://formsubmit.co), a free service that needs no account.

- **First time only:** the first time someone submits the form, FormSubmit emails deauxdesigns@gmail.com a confirmation link. Click it once to turn the form on. After that, every inquiry goes straight to your inbox.
- To test it, submit the form yourself after the site is live.
- To send inquiries to a different email, change the address in the form's `action` in `index.html`:
  `action="https://formsubmit.co/deauxdesigns@gmail.com"`
- A hidden field filters out spam bots.

## Making changes

- **Text and prices:** search `index.html` for the words you want to change and edit them.
- **Portfolio:** to swap a screenshot, replace the matching image in `assets/images/` with a new one of the same name. A wide image (16:10) works best.
- **Colors:** the main colors are deep plum `#221B29`, gold `#D9B97E`, purple `#6E4E8C`, and light grays `#F5F4F2` / `#EBE9E7`.

© 2026 Deaux Designs
