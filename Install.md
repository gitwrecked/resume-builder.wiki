0. Prerequisites global installs: `git, mongo, node, npm`
1.`sudo npm install -g bower gulp nodemon`
2. Clone or download: `https://github.com/gitwrecked/resume-builder.git`
3. Install npm and bower modules: `npm install`
5. Run `gulp css`, output located in `/app/css/style.css`
6. Run `gulp inject` if necessary, injects import statements into head tag of `/app/index.html`
7. Run `gulp test` , ouput located in `/test/reports/output.html`
8. Start node *normal*: `node server.js` *dev*: `nodemon server.js` *styling*: `gulp start`
9. View in browser at http://localhost:3001