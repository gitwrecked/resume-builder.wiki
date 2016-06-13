### Initial workflow
1. Client Form submission
2. Data compiled into json object for transport
3. authenticated, and sent to server controller
4. Server app runs parser and builder services 
5. Server app perists resume data to datastore
6. Notification is sent to admin, email or app Notification
7. Admin logs in, reviews proposed changes
8. Admin exports to template, if Client does not specify template
9. App service sends to client via email, could be manual

### Milestones:
+ [x] git connectivity and workflow
+ [x] Wireframe (project framework)
+ [x] Team details (name, brand)
+ [ ] Domain research and documentation (compiled list of resume rules/tips/dosAndDonts)
+ [ ] Fleshed out ui form
+ [ ] Authenticated requests to app
+ [ ] Parsing reg ex services
+ [ ] Resume building api
+ [ ] Resume editing api
+ [ ] Exportable templates
+ [x] Host on server

### TODO: Groundwork
+ [x] Team details (name, brand)
+ [ ] Domain research and documentation (compiled list of resume rules/tips/dosAndDonts)

### TODO: 1. Client Form submission
+ [ ] style form area on ui for form upload
+ [ ] validation logic
+ [ ] application logic
+ [ ] send form data to server (dummy endpoint)

### TODO: server processing
+ [ ] compile list of resume rules
