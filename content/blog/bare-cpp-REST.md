+++
title = "Bare C++ Rest Service"
author = ["Pranav Madhikar"]
date = 2025-10-04
categories = ["blog"]
draft = false
+++

I've been thinking quite a lot lately about Rest and C++. I don't think is a good idea, mind you, but I think it might be interesting.

To be fair, this, mostly, doesn't seem to make sense. There are many, quite performant, ways to do this, and others have written quite a lot about how to do it, but I'm just curious. Over my time as a programmer, I've always heard of one thing: C++ is difficult and slow to get productive in. Now, I have, and probably most others, have come accept this as a piece of some sort of amalgamation of internet and more-experienced colleague wisdom --- **but**, I never really thought about it in detail.

Before getting into how to serve a REST request in C++, I'd like to spend some time considering the idea of C++ being hard. Every time I've started a new project, the same thing hits me in the face. And that is...


## Software engineering is hard {#software-engineering-is-hard}

In any language. Programming or not.

I don't think the language matters as much honestly. It doesn't matter what language I use. I only know C++ and python, and my knowledge is a sliding scale between not knowing the most basic things like reading a piece of input from `STDOUT` to writing complex code for low latency trading. When I write python for s months or more, I forget basically all C++, and when I write c++ for 6 months or more I forget all C++.

Whenever I pick up or start a new project, I have to go through the annoyingly embarassing and painful process of reminding myself of how to do the most basic things - like for-loops. It really sucks. "I knew how to do this last year. I swear!"

I can't prove it but I'd like to think that this happens to basically everyone. Maybe it doesn't to you - great - but bare with me here.

Say everybody does forget everything they don't use. Then why do we say things like C++ is hard, or slow to get going in. Or any other language for that matter. If I tell a database developer who's been writing C for 20 years, to suddenly spit out a frontend in whatever framework, they'd be slow, sure, but _I think_ they'd be able to write something like a HTTP server in C++, faster than in python --- even though python is supposed to be easier to get started in. This is probably hard to believe for small toy examples,


#### Basic HTTP Server in Python and in C++ {#basic-http-server-in-python-and-in-c-plus-plus}


## So why do people say one language is slower to be productive in that in another {#so-why-do-people-say-one-language-is-slower-to-be-productive-in-that-in-another}

I think it is because, for whatever reason, people have spent a lot of time thinking of some problems in one language vs another. For example, people have spent longer thinking about writing backends in ruby, python, java, or rust that in C++. And therefore, if you want to write a backend, you're better off launching off of others work.

The question, then, is
