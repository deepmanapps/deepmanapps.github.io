---
title: Getting Started with Reactive Programming in Java
date: 2024-05-23 09:00:00 +0000
categories: [Software Engineering, Java]
tags: [java, reactive, spring boot]
image:
  path: /assets/img/reactive-cover.svg
  alt: Abstract representation of Reactive Streams
---

# Introduction to Reactive Programming

Hello guys,

In this post, I’ll try to explain the need for reactive programming, what can be achieved, and what can’t be done with the functional and imperative ways of programming. Answering these questions reveals the foundation of its definition, so let’s start:

## What is the difference between imperative and reactive paradigms?

Can performance indicators of procedural languages change while the resources you provision for your service remain unchanged? Does moving to non-blocking mechanisms with functional programming improve the performance of standalone, cloud-native applications?

As you can see, performance is the key and the reason behind the move to non-blocking mechanisms and this new programming style. Let’s define what reactive programming is.

## What is Reactive Programming?

Reactive programming is a new programming paradigm that makes the application or service asynchronous and non-blocking. In a traditional application, every request to a data source, for example, requires `wait()` time to get the data, which means the thread used for the request is blocked until the data gets pulled. 

Here, the reactive paradigm comes in to make use of the thread in between; that’s why the key is performance. Writing reactive code is not an easy task for developers; therefore, the use of a functional style was necessary for readability and more efficient code. 

Last but not least, reactive programming is based mainly on **Reactive Streams** specifications (publisher, subscriber, subscription, and processor). I’ll write another article for Reactive Streams.

## Project Reactor

From the documentation reference guide, **Project Reactor** is a fully non-blocking reactive programming foundation for the JVM, with efficient demand management (in the form of managing “backpressure”). It integrates directly with the Java 8 functional APIs, notably `CompletableFuture`, `Stream`, and `Duration`. 

It offers composable asynchronous sequence APIs — `Flux` (for [N] elements) and `Mono` (for [0|1] elements) — and extensively implements the Reactive Streams specification. Reactor also supports non-blocking inter-process communication with the `reactor-netty` project. Suited for Microservices Architecture, Reactor Netty offers backpressure-ready network engines for HTTP (including Websockets), TCP, and UDP. Reactive encoding and decoding are fully supported.

## Flux & Mono

It’s very important as a beginner in reactive programming to know these implementation types. Here are some simple snapshots of their definitions:

* **Flux** and **Mono** are reactive types that implement the Reactive Streams Specification.
* **Flux** and **Mono** are part of the `reactor-core` module.
* **Flux** is a reactive type representing **0 to N** elements.
* **Mono** is a reactive type representing **0 to 1** element.

### Timeline Of Mono
![Timeline of Mono Diagram](../assets/posts/reactive_java/timeline-mono.png)
*(Insert your Mono marble diagram here)*

### Timeline Of Flux
![Timeline of Flux Diagram](../assets/posts/reactive_java/timeline_flux.png)
*(Insert your Flux marble diagram here)*

---

Reactive programming is the new way of developing software and services. The adoption of non-blocking mechanisms helps enterprises reduce costs through performance control. 

In the next part, I’ll reveal a practical guide to deeply understand the paradigm with the help of **Project Reactor**, which is the default implementation in the Spring Framework. Please feel free to add your experience in the comments below. **CIAO!**
