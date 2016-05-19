#Technologies Postmortem

**1. Purpose/Objective of POC**

 Bringing Following Tech-Set to the project and team
* ECMAScript 6(for now using typescript)
Brief: Next standards for JavaScript(ECMAScript 5)

* Angular2
Brief: Next version of angular.js

* Webpack
Brief: Helps to transpile ES6 and TS to ES5 and bundling of 	packages.

Choices: For transpile we can use System.js
For bundling we can use Grunt/Gulp.

***
**We will explain three things here “What ,How and Why”**
***

#What :
_1. ECMAScript 6 / Typescript (a little difference from ES6):_
Follows class structure syntax similar to other languages e.g. Java, C++ etc.
Typescript is a superset of JavaScript which supports all standards and syntax of ES5 and ES6(and some of ES7)

_2. Angular2:_
It is next version of angular.js which is now stable(in Beta phase).
Currently it is supported by using typescript syntax but when most 	of the browser will starting the support of ES6 it wont be needed 	this polyfills(A downloadable code which provides facilities that 	are not built into a web browser. It implements technology 		that a developer expects the browser to provide natively).


_3. WebPack:_
It is a library to transpile ES6 and TS to ES5 and bundling of 	packages.

* 	Transpile ES6 and TS to ES5:
For transpile we can also use System.js. It converts our .ts file 	to normal .js file in ES5 untile browser doesnot support ES6/7 
* 	Bundling of JS, CSS and other files(to minimize no. of request)
For Bundling we can also use Grunt/Gulp. It converts our .ts file 	to normal .js file in ES5 until browser does not support ES6/7 

**See:** [Link](https://kangax.github.io/compat-table/es6)

#How :

**ECMAScript 6 / Typescript:**
For now just use the syntax that are as ES6 for typescript
**Angular2:**
Just use ES6 Syntax for and obviously with some changes from angular.js



   `

    import {Component} from '@angular/core';
    import {Router,Routes,ROUTER_DIRECTIVES} from '@angular/router';
    
    import {Login} from '../login/login';
    import {Dashboard} from '../dashboard/dashboard';
    import {Admin} from '../admin/admin';
    let template = require('./app.html');
    
    @Component({
      selector: 'auth-app',
      template: template,
      directives: [ROUTER_DIRECTIVES],
    })
    
    @Routes([
      {path: '/login', component: Login},
      {path: '/dashboard', component: Dashboard},
      {path: '/admin', component: Admin }
    ])
    
    export class App{
      constructor(public router: Router) {
      }
    }`



**WebPack:**
Put specific values in a json file(named webpack.config.js) after 	downloading the package. Thats it you are done.


# Why:

**ECMAScript 6 / Typescript:**

Previous Issues:
1. 	Previously JavaScript was designed only to provide dynamic web-pages but later on companies started to develop large scaled project which was not supported by it. 
2. 	OOPS implementation of JavaScript is also very dirty.
3. 	Because it is loosely typed language its performance is compromised when dealing with data-structure.

Issues Fixes:
1.	Typescript provides us a strongly typed language which helps us to debug when a wrong signature is used by a module.
2.	Cheerio! Now JavaScript also had started to fallow class like structure impalement OOPS concept as most of other languages do.
3.	Int8Array,Int16Array,Int32Array, Float32Array etc are introduced to define 


_**Note:**_ 	Various methods are introduced in ES 6&7 but I’ll explain one very notable method here Object.observe()
The Object.observe() method is used for asynchronously observing the changes to an object. It provides a stream of changes with it’s type in the order in which they occur.

  `_**var obj = {**_
     _**foo: 0,**_
     _**baz: 1**_
   _**};**_

   _**Object.observe(obj, function(changes) {**_
     _**console.log(changes);**_
   _**});**_

   _**obj.baz = 2;**_
   _**// [{name: 'baz', object: <obj>, type: 'add'}]**_

   _**obj.foo = 'hello';**_
   _**// [{name: 'foo', object: <obj>, type: 'update', oldValue: 0}]**_

   _**delete obj.baz; **_
   _**// [{name: 'baz', object: <obj>, type: 'delete', oldValue: 2}] **_`

Browser Support: http://caniuse.com/#feat=object-observe


# Angular2:

**Previous Issues:**

**1.**	Previously angular.js was by non Google product so it was not designed well and it was not reliable for probable future changes.
**2.**	Very confusing syntax for new learner
**3.**	Cross Browser and device Compatibility
**4.**	Not implementing virtual DOM (Which is with ReactJS)
**5.**	Dirty Checking: He He! the worst thing with angular.js because of what developer were bragging it and preferring Knockout and Ember which had own implementation of `Object.observe()` 
***
# Comprision of angular.js, Knockout, Ember, angular.js	
***

**Knockout**

***


1. Dirty Checking
**No**
2. Insertion/Deletion of watched object
**Slow**
3. Data binding with watched object
**Fast**


***
	
**Ember **

***


1. Dirty Checking
**No**
2. Insertion/Deletion of watched object
**Slow**
3. Data binding with watched object
**Fast	**


***

**angular.js**	

***


1. Dirty Checking
**Yes**
2. Insertion/Deletion of watched object
**Fast**
3. Data binding with watched object
**Slow**

***



**Issues Fixes:**
1.	Now angular2 is restructured by top-level developers of Google and made reliable for future changes.
2.	Angular2 fallows browser native method Object.observe() for data binding which makes it extremely fast.
Most of the time we do not use two way data-binding so it removed two way data binding but when we come to a need of it we can enable it on specific objects which again makes it extremely fast.
3.	It fallows ES6 syntax so very easy to understand by new/old user(developers).
4.	Angular 2 gives us the tools we need to build apps for desktop, mobile web, Android, and iOS with different browsers.
5.	Implementing modular DOM for templates and Directives.
6.	Matured: Several large projects here at Google including  AdWords, GreenTea (Google's internal CRM system), and Google Fiber had built in angular2


**WebPack:**

Using Gulp/Grunt and SystemJS separately for bundling and transpiling we can do it altogether with Webpack
Note: No hard attachment with Webpack we can also use other :)


# Project Scenario:
***
1.	Project is finished with angular.js
***
**_ngUpgrade_**
***
If we made large investments in Angular 1 and have created some awesome apps. 
We have **ngUpgrade** for all of you to make it possible to leverage your existing apps and move forward with Angular 2.

**ngUpgrade** lets you mix Angular 2 into your existing Angular 1 application. We'll get to take advantage of Angular 2's improved speed and APIs immediately as we replace components a bit at a time over the course of our releases. 
***
2.	Project is half build with angular.js
***
**_ngForward_**
***
Some teams, with apps that are more sensitive to download size, will want to avoid having both Angular 1 and Angular 2 libraries running in their app simultaneously.  
For this, we have ngForward which lets us to write Angular 1 applications in the syntax of Angular2. This lets our team get used Angular 2 conventions and styles in our apps today and shorten the distance to doing the full upgrade to Angular 2 when we're ready.
***
3.	Project is in starting phase
***
 Obviously we should go for Angular2

# Benefits of using these tech-set

1. Future reliable App: 
No product changes needs after launch because of outdated 	version.
2. Fast with peak performance:
Peak performance of App
3. Building team quality with new technologies
4. Flexible Product

# Drawbacks of using these tech-set
1. Learning time consumed
2. Low initial development speed
3. Less community support

## Thanks