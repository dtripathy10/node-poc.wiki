## Difference between Service, Factory and Provider in AngularJS

##### Reference
+ [Difference between Service, Factory and Provider in AngularJS](https://gist.github.com/Mithrandir0x/3639232)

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