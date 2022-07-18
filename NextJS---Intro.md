## What is NextJS?
https://nextjs.org/
* The React framework for Production - building large scale production app ready easily

* A fullstack framework for ReactJS 

* React is a JavaScript library for building interactive user interfaces
React has to depend on other libraries like redux, router etc. to working effectively 

* A framework is bigger, it has more features than a library and focuses on more things and gives clear guidance/rules on file structure and coding guidelines. 

* Next JS enhances React JS, it solves common problems and makes building React apps easier!

* You will still write React code, components, react features like props, state etc. NextJS adds lot of features and ensures you don't have to include additional third party libraries to solve problems

* There are certain problems which you will need to solve for almost all production-ready React apps: NextJS solves those for you


## Why is NextJS important in React code/ Key Features and Benefits

1. **Built-in Server-side Rendering** support - preparing the content of the pare on the server instead of on the client

**client side rendering**

    * In client side rendering we see the html in view source is empty with just the <div> with root id  
                                                 
    * Users might initially see some loading state for a fraction of second if we are fetching data from the server  
                                      
    * SEO - matters if it's a public page, not so good as page does not have all the content in initial load                              

**server side rendering**

    * That's where server side rendering helps us, data fetching is done at the server and all the pages are rendered on a serve

    * Next JS has built-in server side rendering, it automatically renders 

    * Its great for SEO and initial load, you can see the html content on view source

    * We still have a react app running in our browser

2. **File based routing** 

Eliminates need for routing library 

    * In traditional react we don't have router, we use a third party library for routing to pages in the app. We create a component to write routing code.
    * NextJS eliminates that step - we define pages and routes with files and folders instead of code

    * There is a special pages folder and give js files in that folder, less code, less work and highly understandable concept like our traditional html code

3. **FullStack Capabilities**

Helps add backend code to React project. To build a standalone backend and client side front end code 

     * Easily add backend (server-side) code to Next/React apps
     * Storing data, getting data, authentication etc. can be added to your React projects
     * No need for standalone Rest API project
