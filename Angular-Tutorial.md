## Video Lecture

+ [An Introduction to AngularJS](https://www.youtube.com/watch?v=N8ZH_UYgt-E)

+ [John Papa - 10 AngularJS Patterns - Code on the Beach 2014](https://www.youtube.com/watch?v=UlvCbnKAH3g)

+ [Writing a Massive Angular App at Google NG Conf](https://www.youtube.com/watch?v=62RvRQuMVyg)

+ [AngularJS Fundamentals In 60-ish Minutes](https://www.youtube.com/watch?v=i9MHigUZKEM)

+ [Re-Imagining the Browser with AngularJS](https://www.youtube.com/watch?v=ersEb9vTX3Y)

## Difference between Service, Factory and Provider in AngularJS

```html
<div ng-app="myApp">
  <div ng-controller="MyCtrl">
     <ul>
    <li ng-repeat="x in hellos">
      {{ x }}
    </li>
  </ul>
  </div>
</div>
```

```js
var myApp = angular.module('myApp', []);

//service style, probably the simplest one
myApp.service('helloWorldFromService', function() {
    this.sayHello = function() {
        return "Hello, World!"
    };
});

//factory style, more involved but more sophisticated
myApp.factory('helloWorldFromFactory', function() {
    return {
        sayHello: function() {
            return "Hello, World!"
        }
    };
});

//provider style, full blown, configurable version     
myApp.provider('helloWorld', function() {
    // In the provider function, you cannot inject any
    // service or factory. This can only be done at the
    // "$get" method.

    this.name = 'Default';

    this.$get = function() {
        var name = this.name;
        return {
            sayHello: function() {
                return "Hello, " + name + "!"
            }
        }
    };

    this.setName = function(name) {
        this.name = name;
    };
});


//hey, we can configure a provider!            
myApp.config(function(helloWorldProvider){
		console.log("helloWorldProvider>>");
    helloWorldProvider.setName('World');
});


function MyCtrl($scope, helloWorld, helloWorldFromFactory, helloWorldFromService) {
    
    $scope.hellos = [
        helloWorld.sayHello(),
        helloWorldFromFactory.sayHello(),
        helloWorldFromService.sayHello()];
}
```

```html
<div ng-app="myApp" ng-controller="myCtrl">
    <div test1 test2> </div>
</div>
```

```js
var myApp = angular.module('myApp', []);
myApp.factory('aProvider', function() {
   console.log("factory");
});

myApp.directive("test1", function() {
    console.log("directive setup");
    return {
        compile: function() {console.log("directive compile");}
    }
});

myApp.directive("test2", function() {
    return {
        link: function() {console.log("directive link");}
    }
});

myApp.run(function() {
    console.log("app run");
});

myApp.config( function() {
    console.log("app config");
});

myApp.controller('myCtrl', function($scope) {
    console.log("app controller");
});


```
##### Reference
+ [Difference between Service, Factory and Provider in AngularJS](https://gist.github.com/Mithrandir0x/3639232)

+ [Service vs Factory - Once and for all](http://blog.thoughtram.io/angular/2015/07/07/service-vs-factory-once-and-for-all.html)

+ [AngularJS app.run() documentation?](http://stackoverflow.com/questions/20663076/angularjs-app-run-documentation)

+ [AngularJS Providers Explained](https://gist.github.com/demisx/9605099)


## AngularJS watch
```html
    <div ng-app="watchApp" ng-controller="watchCtrl">
      <div ng-repeat="a in b">
        <input type="text" ng-model="a.value" />{{a.value}}
      </div>
        {{count}}-{{b}}
    </div>
```

```js
angular.module('watchApp', []).controller('watchCtrl', function($scope) {
    $scope.count = 0;
    $scope.b = [{value: 1},
    {value: 2},
    {value: 3},
    {value: 4},
    {value: 5},
    {value: 6}];

    $scope.$watch('b', function() {
        // do something here
        $scope.count += 1;
    }, true);
});
```

##### Reference
+ [$rootScope.Scope](https://docs.angularjs.org/api/ng/type/$rootScope.Scope)

+ [$watch How the $apply Runs a $digest](http://angular-tips.com/blog/2013/08/watch-how-the-apply-runs-a-digest/)