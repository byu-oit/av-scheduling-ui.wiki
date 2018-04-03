### Moving pieces
* Go
* Angular
* Adal

### Dependencies
* [av-scheduling-exchange-microservice](https://github.com/byu-oit/av-scheduling-exchange-microservice)

### Go
The go entry point is server.go. It launches angular.

### Angular
Angular jit builds, then launches against 0.0.0.0:8011

### Adal
Exchange object handling is handled by leveraging the [adal library](https://blogs.msdn.microsoft.com/premier_developer/2017/04/26/using-adal-with-angular2/) from Microsoft.