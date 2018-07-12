# Can Your Code Handle Changing Business Requirements And Operational Requirements?

TL;DR Antares is a system architecture that embodies Clean Architecture principles and can help project teams tolerate greater change in requirements both business and technical.

# Architecture: The Enabler of Change

The art of giving business requirements is one of saying what should happen, when.

The craft of development is that too, but also of creating code that satisfies those requirements.

> Walking on water, and developing software from a specification are equally easy - when both are frozen.
>  ˗  *Deepak, a coworker*

We have to keep up with business requirements. The problem, as we know, is that code tends to become unchangable the more we add to it.

The business goal of Software Architecture is to make the kinds of changes that are frequently requested possible, with higher speed and less risk than without. 

Imagine a house. Imagine you've got to change the gutters on the house, or the siding, and find you can't without endangering the structural integrity of the basement. WHA?

The desired qualities of a Software Architecture, for our purposes here:

- Keep independence of business requirements from each other.
- Allow new requirements to be implemented independent of others.
- Keep independence of business requirements from specific technologies used.

This is what a program, or even a full distributed system (in a [later Post]()), gets when it is built following the Antares architecture, facilitated by the open-source library [Antares Protocol](http://github.com/deanius/antares-ts).

# Case Study - Time Logging and Invoicing

Let's explore how decoupling will help a scenario with typical requirement changes:

You are an independent software developer, who sometimes works with an agency, and picks up new clients periodically. And as you do awesome development work, you log your time. Then, on some schedule, you send invoices. Good so far? The catch is that each time you add a client, you have to change your process for submitting hours. At my last engagement I had to copy my hours into 4 different places: Into my accounting software, into the invoice email I'm sending, into my Agencies' logs, and into the client's own SharePoint time-tracking system. This causes friction at critical times - like the end of the week, when you're trying to leave at 4, and get stuck doing invoicing well into happy hour!!

Clearly, as a technologist (who likes to get paid!) I'd never argue that we don't *need* to send to multiple destinations, or do whatever the client requires! However I would point out that a good architecture would allow me to continue to submit time *as I've always done*, independent of the the idiosynchracies of the current client's exact submission process (or processes).

So we've defined the challenge the rest of this article will explore.

> As a logger of hours,

> in order to focus all my time on doing billable work,

> the time-logging service should be an Agent that works on my behalf, to submit invoices to clients per their requirements, without complicating my process of submitting hours

The way we will do this is to set up a billing pipeline that is **reactive** to the hours sent, and which has pluggable **renderers** that we can use to fulfill a particular client's requirements. We'll also add a particular requirement, which any good architecture ought to provide, which is that the operational characteristics ought to be changeable. In other words, it should be easy to:
 - prioritize or resequence renderers
 - add features like rate-limiting, burst detection, retry with exponential backoff, etc...

With minimal changes to the code or its architecture. Tall enough order? Let's get started!

# Quick Definitions (Don't Skip!)

Or [skip](#refactoring-toward-agency) if you're like me. But first: **Reactive**, and **Renderer**; lets define these terms.

**Reactive** - This is a principle behind React, and a general principle of business and life. If I give you a task to do for me, I can either hover over you until it's completed, or I can give you the task, and possibly give you a way to notify me, and react to that notification.

Let's understand **Reactive** by refactoring some code that is **Imperative** to a Reactive style.

## Imperative - The Opposite of **Reactive**
This is imperative code. Each step 'hovers' waiting for completion. The validation line does stuff in memory only, takes almost no time. The next two occupy a relatively long time 'hovering' for the database to save, and a queue to be written to.

```ruby
# This is imperative code - each step 'hovers' waiting for completion of all previous
def saveTime timeLogEntry
   validate(timeLogEntry)    #   1.5 ms
   timeLogEntry.save!        # 125.0 ms
   queue.write(timeLogEntry) #  30.0 ms
end
```
Though simple to write and read, code like this operates very naively. Picture the following scenario:

> You're at a restaurant, and your waitstaff brings your order to the kitchen counter. Then proceeds to not leave the counter until your food is ready. And the restaurant says the solution to this is to have more wait staff!

Imperative systems necessarily hit problems of scale. The waitstaff could instead check periodically, or even better, the kitchen can holla back (call back), or use a system to notify the waitstaff the order is ready.

It is precisely by moving to Reactive that entire classes of resource problems go away.

## Promises - One Form of Reactivity

Promise based code *is* **Reactive**, however. The `Promise` is an object that will notify us (by calling a function handed into `then`) when the process is done.

```js
// This is reactive code - each step 'reacts' to the previous one
const save = (timeLogEntry) => {
   validate(timeLogEntry)                 #   1.5 ms
      .then(() => save(timeLogEntry))     # 125.0 ms
      .then(() => enqueue(timeLogEntry))  #  30.0 ms
}
```

## Observables - A More Composable Reactivity
There is also the [Observable](https://github.com/tc39/proposal-observable) form of Reactivity, which may look different superficially, but is just as **Reactive** as with Promises.

```js
// Uses RxJS operators to create a combined process which happens sequentially
const save = (timeLogEntry) => {
   concat(
      save(timeLogEntry),
      enqueue(timeLogEntry)
  )
}
```

The general idea of the Observable style is that each rendering process is: represented by a variable, can be canceled, and can react to multiple notifications over time, as opposed to a single reacting to a Promise.

Antares will use the Observable style for reasons explained in a later post, but you don't need to fully understand it now, just be able to recognize it when you see it again.

Crystal clear? One last definition to go, and it's a good one. [Nah, skip it](#refactoring-toward-agency)

## Renderer - Permanent changes to the world

What does it mean to render something? There's the rendering of fat into soap. You may have also heard of an artists' rendering of a subject - a painting, or a statue in their likeness.

What it means to render is: to make a change to the world which you **can not take back**. There's no undo button on renderings. You can only create a new rendering. Think accounting.

> Accountants don't use erasers

Technically, these changes are called *"side-effects"*, created by things called *impure* functions. And we know that in React you do a `render` to update the UI. But there are more things that fit the concept of rendering: writing to a database, sending an email, putting something on a queue... In fact, when we consider these other ways, we may ask if changing the DOM is even in the same category as writing to a database? 

To see that it is - let's conduct this thought experiment: Your site is a clothing site. In the description of a shirt, there is some language that is offensive to overweight people. Now - at what moment do you have a PR problem? When the data goes into the client-side Redux store inside the browser's memory, invisible ? Or when it gets painted to the DOM??

*Q.E.D.*

Writing to the DOM is a rendering. Writing to a queue or database or email is a rendering, and calling a webhook or other API is a rendering. You can't take back the fact that you did these things.

In our example there are two renderings - first, writing the record to the database, and then putting the log entry on a queue.

# Refactoring toward Agency
Now, looking at the code we have, what's strange about it?

```js
const save = (timeLogEntry) => {
   validate(timeLogEntry)                 #   1.5 ms
      .then(() => save(timeLogEntry))     # 125.0 ms
      .then(() => enqueue(timeLogEntry))  #  30.0 ms
}
```

First: We are not meeting our requirements of decoupling renderers from each other; failures in one can affect the
other. What happens if the db save fails? Failures in `save!` can prevent the queue from being written - is this desirable?

Secondly: We are not operationally changable- we have a hard-coded sequentiality between our renderings. The save method will be changing all the time if the business changes its mind on what is to happen, and in what order.

Third: The client will always wait for the sum of the runtimes of all the code. Is this always necessary? Even if we've never once lost a write to the database- could we tell them "You're all set" sooner? Could we add batching, rate-limiting, or retry logic easy-peasy?

OK, Enough talking about the problem. Time to envision a solution. One in which your helpful Agent can take care of all processing tasks for you, and you can react to your agent when they notify you that the work has been completed. Something that looks like this:

```js
// Assume we had a helpful agent to abstract away all these
// back-office processes of rendering for us. If only!
const save = timeLogEntry => {
    let result = agent.process(timeLogEntry)

    result.completed.then(() => {
        alert("You're all set!")
    })
}
```

If only we had such an agent!

[Coming soon: Part 2!]()

