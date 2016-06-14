1. Prerequisites global installs: `git, mongo, node, npm`
1.`sudo npm install -g bower gulp nodemon karma jasmine`
1. Clone or download: `https://github.com/gitwrecked/resume-builder.git`
1. Install npm and bower modules: `npm install`
1. Run `gulp css`, output located in `/app/css/style.css`
1. Run `gulp inject` if necessary, injects import statements into head tag of `/app/index.html`
1. Run `gulp test` , ouput located in `/test/reports/output.html`
1. ignore local config changes using `git update-index --assume-unchanged server/config.json`
1. Start node *normal*: `node server.js` *dev*: `nodemon server.js` *styling*: `gulp start`
1. View in browser at http://localhost:3001