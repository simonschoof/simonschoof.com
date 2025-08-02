+++
draft = true
author = "Simon Schoof"
title = "Do you even test?"
date = "2025-07-03"
description = "Testing a Spring Boot application with a domain core and an embedded database"
tags = [
    "domain-driven-design", 
    "kotlin",
    "spring-boot",
    "embedded-database",
    "testing",
    "unit-testing"
]
series = "cqrs/es backend and testing"
references = [
    { title = "Test pyramid", url = "https://martinfowler.com/bliki/TestPyramid.html" },
    { title = "Unit tests", url = "https://martinfowler.com/bliki/UnitTest.html" },
    { title = "The practical test pyramid", url = "https://martinfowler.com/articles/practical-test-pyramid.html"},
]
+++

This post is the second part of a of a two-part series, in which we build a CQRS/ES backend application with Kotlin and Spring Boot. This part focuses on how to test the different parts of the application and how we can write tests which are integrating a database or a REST controller.

{{< series "cqrs/es backend and testing" >}} 


## Introduction

As we have seen in the {{< prev-in-section "last post" >}}, we have set up a backend application in Kotlin and Spring Boot implementing a CQRS/ES architecture. We have also seen, that test were added to the project, but did not looked further into it. In this post we want to dive deeper into the test structure and explain how we can test the domain and infrastructure code of the project. In addition we will see how the isolation of the domain and the immutability of the aggregates helps us to keep the domain code pure so that it is easier to test and reason about.
To do so we will first give an overview of the different kind of tests and the test pyramid. 
Followed by an overview of different testing styles. Finally we will have a look on how the domain code is tested solely with unit tests and how we can use specialized libraries or test helpers to write integration test for the infrastructure code. The main source for this post is the [practical test pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) by Ham Vocke, which gives a good overview of the different kind of tests and how they should be structured in a project. 

## The test pyramid
Tests should fit to your architecture
- where to focus on which test
- different kind of shapes
### Types of test

## Testing the domain
 
## Testing the persistence 
## Testing the REST controller

## References
