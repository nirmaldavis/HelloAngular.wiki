## Welcome to angular learning

### Angular Bootstrap
Angular initializes automatically upon DOMContentLoaded event or when the angular.js script is evaluated if at that time document.readyState is set to 'complete'. At this point Angular looks for the ngApp directive which designates your application root. If the ngApp directive is found then Angular will:

* load the module associated with the directive.
* create the application injector
* compile the DOM treating the ngApp directive as the root of the compilation. This allows you to tell it to treat only a portion of the DOM as an Angular application.

![Angular stratup](https://docs.angularjs.org/img/guide/concepts-startup.png)

References : 
* Angular Bootstrap - https://docs.angularjs.org/guide/bootstrap



### ngApp

Use this directive to auto-bootstrap an AngularJS application. The ngApp directive designates the root element of the application and is typically placed near the root element of the page - e.g. on the `<body> or <html> ` tags.

There are a few things to keep in mind when using ngApp:

only one AngularJS application can be auto-bootstrapped per HTML document. The first ngApp found in the document will be used to define the root element to auto-bootstrap as an application. To run multiple applications in an HTML document you must manually bootstrap them using angular.bootstrap instead.
AngularJS applications cannot be nested within each other.

Reference : 
* ngApp - https://docs.angularjs.org/api/ng/directive/ngApp

#### ngStrictDi 
ngStrictDi - if this attribute is present on the app element, the injector will be created in "strict-di" mode. This means that the application will fail to invoke functions which do not use explicit function annotation (and are thus unsuitable for minification), as described in the Dependency Injection guide, and useful debugging info will assist in tracking down the root of these bugs.

### orderBy
Orders a specified array by the expression predicate. It is ordered alphabetically for strings and numerically for numbers. 

Example `ng-repeat="friend in friends | orderBy:'-age'"`

Refer @ https://docs.angularjs.org/api/ng/filter/orderBy