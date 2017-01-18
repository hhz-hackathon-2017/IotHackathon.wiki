# HHZ-Photon App - Server

The server does the following:

- Consumes incoming events from the Watson IoT *Photon* device topics.
- Serves the Web Inteface (WI)
- Implements the Websocket connection between the user web interface (WI) and the server.

## Repository:

https://github.com/hhz-hackathon-2017/hhz-photon

---

## How to create an Cloud Foundry (CF) app on Bluemix

1. Go to the Bluemix Catalog and choose `Cloud Foundry Apps` in the `Apps` section from the side nav.

2. Choose `Go`

3. Provide an unique app name

4. click create

5. follow the instruction to download and push your app

---

## Development

### Prereqs

**Install Go**

Instruction can be found here:

https://golang.org/doc/install

**Install Godeps**

Instructions can be found here:

https://github.com/tools/godep


### Setup

#### CF Go App - Structure

The basic Golang CF application has the following structure:

```
├── CHANGELOG.md
├── Godeps
│   ├── Godeps.json
│   └── Readme
├── Procfile
├── README.md
├── app.go
├── manifest.yml
├── static
│   ├── images
│   │   └── newapp-icon.png
│   └── stylesheets
│       └── style.css
└── templates
    ├── _base.html
    └── index.html
```

Lets take a look into the important things:

#### Godeps

Godeps is a convinient depedency tool for GO. All third party libraries and the GO version you want to use is saved in the `Godeps.json` file. By default Bluemix is using Go v1.4.x. We want to change that to the latest GO version 1.7.

1. Open the terminal and navigate to your app directory.

```
$ godep save
```

2. Update to the latest Go version using:

```
$ godep update -goversion
```

3. Check your `Godeps.json` file located in the `Godeps` directory. It should look like this:

```
{
	"ImportPath": "<your-app-dir>/<your-app-name>",
	"GoVersion": "go1.7",
	"GodepVersion": "v74",
	"Deps": []
}
```

#### Procfile

Next, you need to change the `Procfile`, which is a mechanism to define what commands are run by your application. You will find the default  `gohelloworld`, which you need to change to your app name:

```
web: <your-app-name>
```

You're set for development. Now you can push your app back to Bluemix if you like.

#### Web Interface

The templates folder will be deleted and replaced by a direcotry called `public`. This direcotry will contain the AngularJS code which will be served by the Go Web-Server.

---

## HHZ-Photon-Server

### Structure

```
.
├── Godeps
│   ├── Godeps.json
│   └── Readme
├── Procfile
├── wiot
│   └── wiot.go
├── config
│   └── config.go
├── manifest.yml
├── public
├── vendor
└── app.go
```

Beside the direcotries and files created by the default Bluemix CloudFoundry Go application there are additional packages for the Photon service:

**wiot (Watson IoT) package**

This package/class/module contains the code to setup a connection to the IBM WIoT service. It is used in the `main` package to connect to the two *Photon* buttons.

**config/config.go**

The config.go file contains the connection information for the wiot service. This file is created to not publish sensetive data in GitHub. Create the `config.go` file, add the following code and replace the placeholders with your information:

```
package config

type Wiot struct {
	Url       string
	Topic     string
	ClientID  string
	ApiKey    string
	AuthToken string
}

func Get() (Wiot, Wiot) {
	topic := Wiot{
		"tcp://<YOUR-ORG>.messaging.internetofthings.ibmcloud.com:1883",
		"<YOUR-TOPIC>",
		"<YOUR-WIOT-APP-STRING>",
		"<YOUR-API-KEY>",
		"<YOUR-API-TOKEN>",
	}

	topic2 := Wiot{
    "tcp://<YOUR-ORG>.messaging.internetofthings.ibmcloud.com:1883",
		"<YOUR-TOPIC>",
		"<YOUR-WIOT-APP-STRING>",
		"<YOUR-API-KEY>",
		"<YOUR-API-TOKEN>",
	}

	return topic, topic2
}
```

**app.go**

This is the main file which executes the actual service. It brings the web-server, wiot module, and the config together. Furthermore, it implements the processing code for all incomming Photon messages/events.

---

### Server Architecture

![server](images/ser-seq.png)

The `wiot` module sets up connections to the corresponding *Photon* topics. On each incomming message it sends the data to the an Go channel. The WebSocket connection listens to the channel. If an message is pushed to the channel by one of the `wiot onMessage` functions it will process the the data an send it to the UI WebSocket endpoint. 

![server](images/server.png)
