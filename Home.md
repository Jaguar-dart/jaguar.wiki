*Jaguar* is a batteries included, production ready server framework built for speed, simplicity and extensiblity

# 1 Getting started

## 1.1 Installing Dart and Intellij IDE

Install [DartVM](https://www.dartlang.org/install) if you haven't already.

We recommend installing [IntelliJ IDE](https://www.jetbrains.com/idea/) with [Dart plugin for IntelliJ IDE](https://plugins.jetbrains.com/plugin/6351-dart). We believe IntelliJ is the best IDE available for Dart. It makes developing Jaguar.dart applications a breeze.

Alternatively, [atom.io](https://atom.io/) with [dart plugin](https://atom.io/packages/dartlang) is also a good editor.

## 1.2 Getting started tutorial

> TODO

## 1.3 Examples repository

Jaguar has a rich set of boilerplate and examples in [Jaguar-Examples](https://github.com/Jaguar-examples) github organisation. Further, each jaguar project has several examples in `example/` and `test/` directories.

[This page](https://github.com/Jaguar-dart/jaguar/wiki/Examples-and-boilerplates) provides a brief description about the available examples.

# 2 Basics

## 2.1 Routing

* Route handlers
* Request object
* Response object
* Context object
* [Path parameters](https://github.com/Jaguar-dart/jaguar/wiki/Path-parameters)
* [Query parameters](https://github.com/Jaguar-dart/jaguar/wiki/Query-parameters)
* Using Interceptors and Interceptor results
* Context variables
* [Writing new Interceptors](https://github.com/Jaguar-dart/jaguar/wiki/Interceptors)

> TODO

## 2.2 Serialization & parsing body

* [JSON serialization](https://github.com/Jaguar-dart/jaguar/wiki/JSON-serialization)
* [JSON serialization using jaguar_serializer](https://github.com/Jaguar-dart/jaguar/wiki/JSON-serialization-using-jaguar_serializer)
* [Parsing url encoded form body (application/x-www-form-urlencoded)](https://github.com/Jaguar-dart/jaguar/wiki/Parsing-url-encoded-form-body)
* [Parsing form-data body (multipart/form-data)](https://github.com/Jaguar-dart/jaguar/wiki/Parsing-form-data-body)
* [Uploading files](https://github.com/Jaguar-dart/jaguar/wiki/Uploading-files)

## 2.3 Sessions, Authentication and Authorization

* SessionManager
* Authentication
  * Basic authentication
  * Username-password authentication
  * Username-password JSON authentication
* Authorization

> TODO

### 2.3.1 OAuth

> TODO

## 2.4 Database

### 2.4.1 MongoDb

* [Establish connection using Interceptor](https://github.com/Jaguar-dart/jaguar/wiki/MongoDb:-Establish-connection-using-Interceptor)
* [Establish connection manually](https://github.com/Jaguar-dart/jaguar/wiki/MongoDb:-Establish-connection-manually)
* [Insert a document](https://github.com/Jaguar-dart/jaguar/wiki/MongoDb:-Insert-a-record)
* [Get a document by Id](https://github.com/Jaguar-dart/jaguar/wiki/MongoDb:-Get-a-document-by-Id)
* Get all documents
* Update a document
* Delete a document

> TODO

### 2.4.2 PostgreSQL

* [Establish connection using Interceptor](https://github.com/Jaguar-dart/jaguar/wiki/PostgreSQL:-Establish-connection-using-Interceptor)
* [Establish connection manually](https://github.com/Jaguar-dart/jaguar/wiki/PostgreSQL:-Establish-connection-manually)
* Insert a record
* Get a record by Id
* Get all records
* Update a record
* Delete a record

> TODO

### 2.4.3 MySQL

* Establish connection using Interceptor
* Establish connection manually
* Insert a record
* Get a record by Id
* Get all records
* Update a record
* Delete a record

### 2.4.4 ORM

> TODO

