### Initial workflow
1. Client logs in/registers
1. Client Form submission
1. Data compiled into json object for transport
1. authenticated, and sent to server controller
1. Server app runs parser and builder services 
1. Server app perists resume data to datastore
1. Notification is sent to admin, email or app Notification
1. Admin logs in, reviews proposed changes
1. Admin exports to template, if Client does not specify template
1. App service sends to client via email, could be manual

### Refactoring
+ [ ] Divide up modules, currently all components in `resumebuilder.app`

### Milestones:
+ [x] git connectivity and workflow
+ [x] Wireframe (project framework)
+ [x] Team details (name, brand)
+ [ ] Domain research and documentation (compiled list of resume rules/tips/dosAndDonts)
+ [ ] Fleshed out ui form
+ [x] Authenticated requests to app
+ [ ] Parsing reg ex services
+ [ ] Resume building api
+ [ ] Resume editing api
+ [ ] Exportable templates
+ [x] Host on server

### TODO: Groundwork
+ [x] Team details (name, brand)
+ [ ] Domain research and documentation (compiled list of resume rules/tips/dosAndDonts)
+ [ ] Unit tests for errythang

### TODO: Client Form submission
+ [ ] password salt on register/login
+ [ ] style form area on ui for form upload
+ [ ] validation logic
+ [ ] application logic
+ [ ] send form data to server (dummy endpoint)

### TODO: server processing
+ [ ] compile list of resume rules
