#### Purpose  
>This project is more to help you all become better developers in general. Like I said before, the actual frameworks and languages we learn doesn't matter because that always changes. What you should get out of this project is learning how to pick up a language, read through the documentation, and start contributing to a project as quickly as possible. And at the end of it, you have another item to add to your portfolio which you can showcase and let employers know that you are passionate about coding. Showing that you have software projects outside of your day job is definitely something that can help get you hired for any job, and being able to rapidly pick up a project/framework and provide value will help you excel.
-Arun

Resume tool for edit/proofread/format/styles/guidelines  
Primary Audience: IT professionals  
Timeframe: 1 Month (4 weeks)  
Use Cases:
   + Customer information Input Form, including template selection
   + Automated Processing (proofreading, parsing into domain objects, annotations)
   + Admin review form
   + Admin export and email of resume  
Requirements
   + Customer Database
   + Resume Input Form
   + Resume Parser Service
   + Resume Exporter Service 
   + Templates 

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
