#Components

##AngularJs
The UI was build with [AngularJs](https://angularjs.org/) wich is a structural framework for dynamic web apps.
To add AngularJs to your project you just have to download the library from the official website and add it to your javascript folder.

##JQuery
[JQuery](https://jquery.com/) is a fast, small, and feature-rich JavaScript library. 
We use the CDN library from JQuery to build the Voting-diagrams.

##Bootstrap
[Bootstrap](http://getbootstrap.com/) makes front-end web development faster and easier.
We use Bootstrap for the styling of the UI. To add Bootstrap to your project you just have to download the
library and add it to your css folder.

##CanvasJS
To show the incoming votes we use [CanvasJS](http://canvasjs.com/). With that our chart are responsive & can run across devices including iPhone, Android, Desktops, etc.

#Structure

 ![struct]( https://github.com/hhz-hackathon-2017/IotHackathon/blob/master/structure.png) 

###index.html
All librarys, controller, models and router are bound in the index.html.
By using the AngularJs widget "ui-view" the individual html pages are loaded dynamically to the index.html.

`
  <div ui-view>
        <!--Content here -->
  </div>
`
###app.model
To get structure to our project external libraries are separated from our own doveloped libraries.

###core.model
In the core model third party libraries are added.

###core.router
The core router is responsible for the routing between the individual html pages and the other routers. In case of non-existent destination addresses, the dashboard is always called.

`
$urlRouterProvider.otherwise("/dashboard");
`

##dashboard

###dashboard.ctr.js
In the ctr




