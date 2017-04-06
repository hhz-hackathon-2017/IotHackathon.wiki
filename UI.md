# Components

## AngularJs
The UI was build with [AngularJs](https://angularjs.org/) wich is a structural framework for dynamic web apps.
To add AngularJs to your project you just have to download the library from the official website and add it to your javascript folder.

## JQuery
[JQuery](https://jquery.com/) is a fast, small, and feature-rich JavaScript library. 
We use the CDN library from JQuery to build the Voting-diagrams.

## Bootstrap
[Bootstrap](http://getbootstrap.com/) makes front-end web development faster and easier.
We use Bootstrap for the styling of the UI. To add Bootstrap to your project you just have to download the
library and add it to your css folder.

## CanvasJS
To show the incoming votes we use [CanvasJS](http://canvasjs.com/). 
With CanvasJs and the connection via websockets to the hhz-proton-server we make responsive charts which run across devices.

# Structure

 ![struct]( https://github.com/hhz-hackathon-2017/IotHackathon/blob/master/structure.png) 
#### Example for loading behaviour
 ![agView](https://github.com/hhz-hackathon-2017/IotHackathon/blob/master/angular.view.png)

### index.html
All librarys, controller, models and router are bound in the index.html.
By using the AngularJs widget "ui-view" the individual html pages are loaded dynamically to the index.html.

```
  <div ui-view>
        <!--Content here -->
  </div>
```
### app.model
To get structure to our project external libraries are separated from our own doveloped module-libraries.

```
(function () {
  angular.module('hackarthon',[

    'hackarthon.core',
    'hackarthon.dashboard'

  ]);
})();
```

### core.model
In the core model third party libraries are added. actually we don't use other angular libs but we provide with the core model scalability,  you can just inject angular libs to the root scope by reference the third party libraries in the core model.

```
(function () {
  angular.module('hackarthon.core',[

    'ui.router',
    'third-party'

  ]);
})();

```

### core.router
The core router is responsible for the routing between the individual html pages and the other routers. In case of non-existent destination addresses, the dashboard is always called.

```
(function(){
    angular
        .module('hackarthon.core')
        .config(function($urlRouterProvider, $stateProvider){
          $urlRouterProvider

            .otherwise('/dashboard');
        });
})();
```

## dashboard

### dashboard.ctr.js
#### connection
In the dashboard.ctr is the logic for the connection to the hhz-prton-serve impemented.

```
          ws = new WebSocket("ws://"+ window.location.host + "/ws");

          ws.onopen = function (e) {
            console.log("onopen:", arguments);
          };

          ws.onclose = function (e) {
            console.log("onclose:", arguments);
          };

          ws.onmessage = function (e) {
            console.log("onmessage:", arguments);
            var data = JSON.parse(e.data);
            updateChart(data.data);
            updateChart2(data.data);
          };

          ws.onerror = function (e) {
            console.log("onerror:", arguments);
          };
        };
```

#### chart object
To show our chart in the Ui a block-chart object was createt and initialized with CanvasJS.

```
	var chart = new CanvasJS.Chart("chartContainer",{
      			title: {
      				text: "Lecture Voting"
      			},
      			axisY: {
      				suffix: " votes"
      			},
      			legend :{
      				verticalAlign: 'bottom',
      				horizontalAlign: "center"
      			},
      			data: [
      			{
      				type: "column",
      				bevelEnabled: true,
      				indexLabel: "{y} votes",
      				dataPoints: dps
      			}
      			]
      		});
```
When a student click on the button the function "onmessage()" updating the chart-object by setting the new data points and render the chart-object.

```
         var updateChart = function (data) {
              switch (data.button) {
                case 'like':
                  dps[0] = {label: data.button , y: data.count, color: 'green'};
                  break;
                case 'dislike':
                  dps[1] = {label: data.button , y: data.count, color: 'red'};
                  break;
                default:

              }
      			chart.render();
      	  };
```

In the frontend the block-chart-tag will be then refreshed.
```
<p id="chartContainer" style="height: 300px; width: 800;">
```
## User Web Interface

Check the UI:

http://hhz-photon.eu-gb.mybluemix.net/#/dashboard




