SHALU KHEBANG — PERSONAL PORTFOLIO
==================================

FILES
-----
index.html   The page content and sections.
style.css    Colours, layout, fonts, spacing and responsive design.
script.js    Small interactions: mobile navigation and current year.
assets/      Put your photos, CV PDF and other images here.

RUN LOCALLY IN VS CODE
----------------------
1. Extract this ZIP into a folder, for example: shalu-portfolio.
2. Open Visual Studio Code.
3. Choose File > Open Folder... and select shalu-portfolio.
4. Open Extensions (four squares icon) and install "Live Server" by Ritwick Dey.
5. Right-click index.html and choose "Open with Live Server".
6. Your browser should open a local address similar to http://127.0.0.1:5500.

EDIT YOUR DETAILS
-----------------
- Text and project links: open index.html and search for the text you want to change.
- Colours and visual style: edit the variables at the top of style.css.
- Mobile menu behaviour: script.js.
- To add your photo: copy it into assets/ and add an <img> tag in index.html.
- To add your CV: copy your PDF into assets/ as Shalu-Khebang-CV.pdf, then add a link:
  <a href="assets/Shalu-Khebang-CV.pdf" target="_blank">View CV</a>

PUBLISH WITH YOUR EXISTING .COM.NP DOMAIN
-----------------------------------------
This is a plain HTML/CSS/JavaScript website. It does not need React, Node.js,
npm, a database, or a build command. You can upload these files to any hosting
account that supports static websites and has a file manager / public_html folder.

Typical cPanel hosting steps:
1. Sign in to the hosting provider where your domain's website hosting is set up.
2. Open cPanel > File Manager.
3. Open public_html (the main website folder).
4. If there is an old website there, download a backup before replacing anything.
5. Upload the ZIP file into public_html.
6. Select the ZIP and choose Extract.
7. IMPORTANT: index.html, style.css and script.js must be directly inside
   public_html, not inside an extra shalu-portfolio subfolder.
8. Visit https://shalukhebang.com.np/ and test the page on mobile and desktop.
9. Enable/confirm SSL so the site loads over HTTPS.

DOMAIN VS HOSTING
-----------------
Registering shalukhebang.com.np gives you the domain name. You also need web
hosting (a server/storage account) and the domain's DNS must point to that
hosting. If you only registered the domain, the website will not be published
until you choose hosting and configure DNS. Ask your domain registrar/host for
the correct nameservers or A record values; do not guess these values.

GITHUB BACKUP
-------------
You can also keep the source on GitHub:
1. Create a new public repository, e.g. shalu-portfolio.
2. In VS Code, open Terminal > New Terminal.
3. Run these commands (replace the URL with your new repository URL):

   git init
   git add .
   git commit -m "Create personal portfolio"
   git branch -M main
   git remote add origin https://github.com/Shalu-Khebang/shalu-portfolio.git
   git push -u origin main

GitHub Pages can host a static site, but connecting a .com.np custom domain
requires DNS records at your domain provider. If you use cPanel hosting,
uploading to public_html is usually the simplest path.

BEFORE PUBLISHING
-----------------
- Check all project links and social links.
- Add a downloadable CV only if you want your phone/email and full CV public.
- Confirm your hosting plan and DNS with your provider.
- The portfolio text is based on the CV you supplied; update anything that
  has changed before publishing.
