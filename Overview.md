# <a href="https://github.com/cydran/cydran" target="_new" id="top">Cydran</a>
An unobtrusive Javascript presentation framework.

## Heads-Up
<img src="./img/cookbook.png" width="32" /> A "recipie" icon indicates a link to more expansive or recipie-based approaches to various Cydran principles or concepts.  Code examples in this documentation are based in <a href="https://www.typescriptlang.org" target="_new">Typescript</a> and pure Javascript - version <a href="https://en.wikipedia.org/wiki/ECMAScript#5th_Edition" target="_new">ES5</a> or more current.  There are uses of terminology common in web development - such as DOM (document object model) - included in this documentation and is assumed to be understood.  Such term definitions not explictly defined are easility available from many online/public sources such as found at [https://www.imaginanet.com/dictionary-on-web-design-and-programming.html](https://www.imaginanet.com/dictionary-on-web-design-and-programming.html)

## Introduction
Cydran is a <a href="https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel" target="_blank">Mvvm-style</a> component library created for simple and/or complex web applications to be run in client-side devices and browsers.  It is not a server API. It is a presentation framework. To better understand Cydran, familiarity with some basic topics is recommended.

## Formal Programming Topics:
* DDD (<a href="https://en.wikipedia.org/wiki/Domain-driven_design" target="_blank">Domain Driven Design</a>)
* TDD (<a href="https://en.wikipedia.org/wiki/Test-driven_development" target="_blank">Test Driven Development</a>)
* OOP (<a href="https://en.wikipedia.org/wiki/Object-oriented_programming" target="_blank">Object Oriented Programming</a>)
    * Encapsulation - Hiding of data implementation by restricting access to public methods. Instance variables are kept private and accessor methods are made public.
    * Abstraction - A concept or an idea which is not associated with any particular instance.
    * Inheritance - Expressing ***“is-a”*** and/or ***“has-a"*** relationship between two objects.
    * Polymorphism - One name many forms, inclusive of both static and dynamic types.
* Behaviour Driven Development - A combination of DDD, TDO, and OOP

## Suplimental Topics:
* <a href="https://en.wikipedia.org/wiki/Service_discovery" target="_blank">Service Discovery</a>
* <a href="https://en.wikipedia.org/wiki/Dependency_injection" target="_blank">Dependency Injection</a>
* IoC (<a href="https://en.wikipedia.org/wiki/Inversion_of_control" target="_blank">Inversion of Control</a>)
* <a href="https://en.wikipedia.org/wiki/Declarative_programming" target="_blank">Declarative</a> and/or <a href="https://en.wikipedia.org/wiki/Functional_programming" target="_blank">Functional</a> Programming
* <a href="https://en.wikipedia.org/wiki/Design_Patterns" target="_blank">Design Patterns</a>
    * Creational - create objects, rather than having to instantiate objects directly
    * Structural - use of inheritance to compose interfaces and define ways to compose objects to obtain new functionality
    * Behavioral - communication between objects
* CI/CD (<a href="https://en.wikipedia.org/wiki/CI/CD" target="_blank">continuous integration/continuous delivery</a>)
* SCM (<a href="https://en.wikipedia.org/wiki/Version_control" target="_blank">source control/version managment</a>)

## Typical Technology Stack/Dev Environment
Development tools are myriad, robust, and really depend upon the preference and taste of the developer or organization. A typical development stack may appear as follows:
* Source control client - we prefer <a href="https://git-scm.com/" target="_blank">git</a>, but any reasonable version control is preferrable over none.
* IDE/Editor - Eclipse, Netbeans, VSCode, Notepad++, BBEdit, VIM, etc - anything that will facilitate source creation/editing
* Client development runtime - <a href="https://nodejs.dev/" target="_blank">Nodejs</a> may be part of the dev stack, but not required for Cydran.  Building a SPA (single-page application) may be a requirement if a JS bundler is involved, such as <a href="https://webpack.org" target="_blank">WebPack</a> or <a href="https://en.parceljs.org/" target="_blank">Parcel</a>.  Cydran can be utilized as both a module with Nodejs or as a vanilla JS library.
* Web browser with <a href="https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_are_browser_developer_tools" target="_blank">developer tools enabled</a>

## Web Technologies Tech Stack
* HTML (v5 recommended)
* Javascript (ES5 or better)
* CSS (less or scss/sass)


## Cydran Specific Topics

 The Cydran API is delineated into a few high-level concepts supporting various areas of application functionality:

* [scoped property	](#concept.properties)
* [stage builder](#concept.stagebuilder)
* [stage](#concept.stage)
* [arguments builder](#concept.argumentsbuilder)
* [cydran capacity](#concept.capacity)
* [cydran module](#concept.module)
* [cydran component](#concept.component)
* [expression](#concept.expression)
* [component template](#concept.template)
* [logging](#concept.logging)
* [messaging/pubsub](#concept.pubsub)
* [state machine](#concept.state)
* [third-party libraries](#concept.3rdparty)

## Concepts

> ### <a id="concept.properties" />Properties

> ### <a id="concept.stagebuilder" />builder

> ### <a id="concept.stage" />Stage

> ### <a id="concept.argumentsbuilder" />argumentsBuilder

> ### <a id="concept.capacity" />Cydran capacity

> ### <a id="concept.module" />Module

> ### <a id="concept.component" />Component

> ### <a id="concept.expression" />Cydran expression

> ### <a id="concept.template" />Component template

> ### <a id="concept.logging" />Logging

> ### <a id="concept.pubsub" />Messaging/PubSub

> ### <a id="concept.state" />State machine

> ### <a id="concept.statebuilder" />State machine builder

> ### <a id="concept.pubsub" />3rd-party libraries
