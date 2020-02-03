## Introduction

In this section, we will examine the extremely popular JavaScript framework, [React.js](https://reactjs.org/)&mdash;states, components, and JSX. Afterwards, we'll continue with our previous section's project by adding React functionality.

> *Note*: The official React.js tutorial, like its parent social media company, is **hot garbage**. Use our suggested list from [here](https://github.com/blockchainpsu/blockchain-essentials-spring2020/wiki/Full-Stack-Development#additional-information) instead.

We will cover the following: 

- [What is React?](#What-is-React)

## What is React?

React works by managing **states** within carefully-defined **components** that render certain interfaces for the frontend. Let's examine how each of these play together to create something more.

### Components

**Components** define what React should do and return what React should display on the screen when the website loads, or under certain conditions. Most of the time, we'll see components defined as functions.

```javascript
// Make sure to import React
import React from 'react'

const ExampleComponent = (props) => {
  //...
}
```

The `props` are *properties* (parameters) of the component that will be crucial during their creation. 

Example components could include a website's navigation bar, its body, a table, a list of elements, et cetera. Very importantly, some of these components can fit within other components.

#### Component Hierarchy

By React convention, it's smarter to **compartmentalize** your components rather than rewrite something over and over again. This saves you development time, makes your code easier to read, and allows you to perform edits to all component elements quickly.

For example, look at the following pseudocode:

```javascript
const List = (props) => {
  return  (
    element1(content=c1)
    element2(content=c2)
    element3(content=c3)
    element4(content=c4)
    //...
    elementn(content=cn)
  )
}
```

I have *n* elements within my `List` component that will display when I render `List`. Each element is a separate entity. If *n* is small, then maybe I can manage them all. But if *n* is, say, 1000, then it becomes costly to edit all of my elements, in terms of development time. 

Now let's see an example where I take advantage of components.

```javascript
const Element = (props) => {
   // do something ...
}

const List = (props) => {
  return  (
    Element(content=c1)
    Element(content=c2)
    Element(content=c3)
    Element(content=c4)
    //...
    Element(content=cn) // nth Element
  )
}
```

By creating a new component, I can now change all of my Elements at once by editing my Element component. This saves time during debugging and the development cycle, and makes it more obvious where my Elements are coming from.

If you know about functional programming methods, such as `map`, this becomes even simpler:

```javascript
const Element = (props) => {
   // do something ...
}

const List = (props) => {
  const contents = [ c1, c2, c3, ..., cn ]  // assuming contents are in an array

  return  (
    {}    
  )
}
```