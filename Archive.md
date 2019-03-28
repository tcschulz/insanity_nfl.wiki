### 2/28/19

```javascript
var http = require("http");
var express = require('express');
var app = express();
var bodyParser = require('body-parser');
var urlencodedParser = bodyParser.urlencoded({ extended: true });
 
// Running Server Details.
var server = app.listen(8082, function () {
  var host = server.address().address
  var port = server.address().port
  console.log("Example app listening at %s:%s Port", host, port)
});
 
 
app.get('/form', function (req, res) {
  var html='';
  html +="<body>";
  html += "<b>Insanity NFL</b></p>";
  html += "<form action='/thank'  method='post' name='form1'>";
  html += "Favorite NFC North Team:</p><input type= 'text' name='team'></p>";
  html += "Favorite NFC North Player:</p><input type='text' name='player'></p>";
  html += "Poll: Do you like Brett Favre? </p><input type='text' name='favre'></p>";
  html += "Poll: Do you think Aaron Roggers is better than Brett Favre? </p><input type='text' name='arod'></p>";
  html += "<input type='submit' value='submit'></p>";
  html += "<INPUT type='reset'  value='reset'></p>";
  html += "</form>";
  html += "</body>";
  res.send(html);
});
 
app.post('/thank', urlencodedParser, function (req, res){
  var reply='';
  reply += "Your favorite team is: " + req.body.team +"</p>";
  reply += "Your favorite player is: " + req.body.player+"</p>"; 
  reply += "Do you like Brett Favre? " + req.body.favre+"</p>";
  reply += "Do you think Aaron Roggers is better than Brett Favre? " + req.body.arod;
  res.send(reply);
 });

```

- Install express: "npm install express"
- "node insanity_test.js"

![](https://github.com/tcschulz/project_extras/blob/master/form-2019-02-28%2015-29-07.png)

![](https://github.com/tcschulz/project_extras/blob/master/form2-2019-02-28%2015-30-37.png)


### 3/2/19

- Create AWS account
- Launch instance in EC2 management console


### 3/10/19

- React tutorial: build tic-tac-toe game

### 3/13/19

Try Django
- Update python: http://ubuntuhandbook.org/index.php/2017/07/install-python-3-6-1-in-ubuntu-16-04-lts/
- Install Django: https://docs.djangoproject.com/en/2.1/intro/install/
   - Note: skip setting up DB
- https://docs.djangoproject.com/en/2.1/intro/tutorial01/
- https://docs.djangoproject.com/en/2.1/intro/tutorial02/
- https://docs.djangoproject.com/en/2.1/intro/tutorial03/
- https://docs.djangoproject.com/en/2.1/intro/tutorial04/

### 3/16/19

- https://docs.djangoproject.com/en/2.1/intro/tutorial05/
- https://docs.djangoproject.com/en/2.1/intro/tutorial06/

## 3/18/19

- https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html
- https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys
- https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html#Using_CreateAccessKey
- https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-configuration.html


## 3/26/19

(https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_nodejs_express.html)

```
mkdir insanity_nfl
npm install -g express-generator
sudo npm install -g express-generator
express
sudo npm install
npm start
git init
geany .gitignore
eb init --platform node.js --region us-west-2

....

```

- Create security credentials
(https://console.aws.amazon.com/iam/home?#/security_credentials)

- Deploy basic Express app:
![](https://github.com/tcschulz/project_extras/blob/master/Screenshot%20from%202019-03-26%2012-36-05.png)

## 3/27/19

https://teamtreehouse.com/library/creating-a-registration-form-with-pug-jade-2





## Sources:
1. http://www.codeexpertz.com/blog/nodejs/nodejs-creating-html-form-post-method
2. https://expressjs.com/en/starter/installing.html
3. https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-1-d67367ac5171
4. https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-reboot.html
5. https://reactjs.org/tutorial/tutorial.html
6. https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript


