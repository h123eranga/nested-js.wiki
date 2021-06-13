# nested-js

## Introduction

nested-js is a javascript library which is rendering elements for DOM.

## How to install?

install the latest nested-js using npm

```
npm i @capsular/nested-js
```

## How to use?

create functions for custom components and inject it's content into DOM elements using "renderContent" function.

## What is renderContent?

renderContent required two parameters component and the DOM element.

## Example

```
renderContent(App, document.getElementById('root')
```

## nested-js Elements

All the HTML elements are available to add in components.

## Example

div, h1, span, p, table, td, tr, tbody, button, br, hr, ...

## nested-js event

All the DOM events available to use

## Example

onclick, onchange, onkeypress, onblur, ...

## How to create components

```
div(
    'This is a div element',
    h1('This is an h1 element'),
    button(
        // this is a button element
        'Click',
        // binding an event and add a handler function
        onclick(buttonClickHandler)
    )
)

function buttonClickHandler() {
    alert('button element clicked')
}
```