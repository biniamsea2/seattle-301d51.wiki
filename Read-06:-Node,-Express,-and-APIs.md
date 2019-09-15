What is Node.js?
- In laymen terms Node.js is a program we can use to execute JavaScript on our computers. It’s a JavaScript runtime.

How do you install Node.js?
- Many websites will recommend that you head to the official Node download page and grab the Node binaries for your system. While that works, the site would suggest that you use a version manager instead. This is a program which allows you to install multiple versions of Node and switch between them at will. There are various advantages to using a version manager. For example, it negates potential permission issues which would otherwise see you installing packages with admin permissions.

Verify Installment:
- You can check that Node is installed on your system by opening a terminal and typing node -v. If all has gone well, you should see something like v8.9.4 displayed. This is the current LTS version at the time of writing.

What is Npm? How to verify npm installment:
- As mentioned earlier, Node comes bundled with a package manager called npm. To check which version you have installed on your system, type npm -v.

What is Node.js and npm used for?
- They’re used to install (npm) and run (Node) various build tools — tools designed to automate the process of developing a modern JavaScript application.

- These build tools come in all shapes and sizes, and you won’t get far in a modern JavaScript landscape without bumping into them. They can be used for anything from bundling your JavaScript files and dependencies into static assets, to running tests, or automatic code linting and style checking.

What are the advantages of Node.js?
- Aside from speed and scalability, an often touted advantage of using JavaScript on a web server — as well as in the browser — is that your brain no longer needs to switch modes. You can do everything in the same language, which, as a developer, makes you more productive (and hopefully, happier). For example, you can share code between the server and the client.

- Another of Node’s big pluses is that it speaks JSON. JSON is probably the most important data exchange format on the Web, and the lingua franca for interacting with object databases (such as MongoDB). JSON is ideally suited for consumption by a JavaScript program, meaning that when you’re working with Node, data can flow neatly between layers without the need for reformatting. You can have one syntax from browser to server to database.

- Finally, JavaScript is ubiquitous: most of us are familiar with, or have used JavaScript at some point. This means that transitioning to Node development is potentially easier than to other server-side languages. To quote Craig Buckler in his Node vs PHP Smackdown, JavaScript might remain the world’s most misunderstood language — but, once the concepts click, it makes other languages seem cumbersome.

Attached below is the node execution model:
https://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2012/10/1516152673node_event_loop.png