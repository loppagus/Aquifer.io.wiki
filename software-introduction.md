## The Aquifer.io platform


#### The program flow is as follows:

Probes and relays display state changes as electrical values, these values are collected by a micro-controller. The micro saves these values to an sd card, the data can be transmitted directly or transmitted as packets to a server. The server then servers the data to frontend. 

Easier said than done. But luckily this is accomplishable with mostly only introductory languages.

### Languages

| name | purpose | Description | 
| ------ | ------ | ----------- |
| c  | data is collected from probes transported to a data storage, then relayed via http | medium-low level language  but using arduino ide programming is very beginner friendly|
| php | php will be used to interface with the sql sever serving and uploading data from the micro controller | language is pretty straight forward and not a lot is needed |
| JS  | most front-end functionality will be programmed with JS or a library of it | high level language which is a good language to know + node.js |
| HTML  | used a lot in ionic.io for the front end | high level language, usually the first language people learn |
| CSS | Styling | high level language, usually learned side by side with HTML |

### Frameworks

| Option | Description |
| ------ | ----------- |
| data   | path to data files to supply the data that will be passed into templates. |
| engine | engine to be used for processing templates. Handlebars is the default. |
| ext    | extension to be used for dest files. |
