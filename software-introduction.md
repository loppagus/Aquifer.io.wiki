## The Aquifer.io platform


#### The program flow is as follows:

Probes and relays display state changes as electrical values, these values are collected by a micro-controller. The micro saves these values to an sd card, the data can be transmitted directly or transmitted as packets to a server. The server then servers the data to the frontend. 

Easier said than done. But luckily this is accomplishable with mostly only introductory languages.

### Languages

| name | purpose | Description | 
| ------ | ------ | ----------- |
| [C/C++ (arduino)](https://www.arduino.cc/en/Reference/HomePage)  | data is collected from probes transported to a data storage, then relayed via http | medium-low level language  but using arduino ide programming is very beginner friendly|
| php| php will be used to interface with the sql sever serving and uploading data from the micro controller | language is pretty straight forward and not a lot is needed |
| JS  | most front-end functionality will be programmed with JS or a library of it | high level language which is a good language to know + node.js |
| HTML  | used a lot in ionic.io for the front end | high level language, usually the first language people learn |
| CSS | Styling | high level language, usually learned side by side with HTML |

### Frameworks

| name | Description | Use|
| ------ | -------- | -------- |
| Electron.io   | HTML and node.js based desktop side app application chromium based system exploiting npm modules any very good system to build applications quickly and with an front end that can be built with css or any other js framework like bootstrap | (Prototype) make an easy to learn system that can be deployed on any system (Win, OSX, LINUX). |
| SLQ server | can be any SQL sever , WAMP, LAMP, MAMP. | A server that can be accessed via http that server and store data |
| Ionic.io | A HTML based app system which uses angular to control all the components which is then built for a specific platform: Android, IOS. | HTML and Angular make an reasonably easy platform to learn and build a working app which can interface with http |
| Arduino | Using the arduino ide we can use the arduino bootloader on the micro controller. We lose some space but it increased ease of learning and makes things fairly stream-line to use.  |

*******

The design of the software is completely based around data flow. HTTP protocol is used to get data the server to the application regardless of the framework. At this moment the goals is to create an easy to build and design app. Ionic is kind of perfect for this. Built around Angular, we can interface with a server and call data. The arrays that are being created and sent between the server the and microcontroller can be simply be 1 , 0 . This will call high's and low's turing on and off arrays for manual control. The probes will simply dump data to the sever than can be used simply as a storage location for the data that can be called on by an app. 

*******

# App design 

Ionic is pretty nifty to say the least. I'm not an expert on it but read up on it before trying to us it....
The idea is simply that using angular to call on a http get and read string from php file that will display the sql query. That Query will Be an array of numbers. 



```javascript
.controller('dataCtrl',function($scope, $http){
   /n $http.get("http://localhost:80/aquifer.io/data.php")
    .then(function (response)`
      {
      $scope.data = response.data.records;}`
     );
```

Taking that data we can easly build Js interface. Currently in development. That being said I've pumped out some Wire-frames and got to building the core of the app.
 
![wire frame](https://raw.githubusercontent.com/loppagus/Aquifer.io/master/documentation%20resources/proto1%20documents/app_lay_out_1.jpg)

![ionic base](https://raw.githubusercontent.com/loppagus/Aquifer.io/master/documentation%20resources/designs/prototype_app.jpg)


*******


#Micro controller


To control the micro controller we have to first build it. Then currently using an FTDI chip to upload sketches to the arduino bootloader which is burned onto the chip. The IDE will make it easy to program and interface with the chip. The chip will first check for the files in the SD to make sure it can write to them. The file will store the values collected from the probes as well as the states of the Relays. This is important. The relay states will be stored as values 0 , 1. This means if we change that value in the server when we update the chip with the new state the relay will trigger. 


The chip will transfer the data via http protocol to the server either via ethernet or wifi. Then the app will take over from there. 
