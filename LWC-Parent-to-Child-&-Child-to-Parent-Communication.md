### Contents
* [Key Instructions](#key-instructions)
* [Parent-to-Child](#parent-to-child-communication)
* [Child-to-Parent](#child-to-parent-communication)
* [Communication between standalone components](#Communication-between-standalone-components)

## Key Instructions
   - The character that separates the namespace from the component name must be a dash.
   - The component name must be indicated in the kebab case. This means that if the component name is something like myCamelCaseName, the reference in the markup will be my-camel-case-name. This change has been done to follow web standards.
   - The ending tag is compulsory
---
## Parent-to-Child Communication
##### Points to Remember:
  - Owner:- The owner(Parent) is the component that owns the template. The owner controls all the composed components that it contains. The owner can:
    - Set public properties on composed components
    - Call methods on composed components
    - Listen for any events fired by the composed components

##### Details
 - Parent Component will call Child component and need to pass the property attributes/parameters.
 - On the child component we need to define a public property. ```@api``` decorator is making the property available to be set via an attribute (same name) on component instantiation.
 - Public properties are properties annotated with the ```@api``` decorator. Decorators are not more than functions that are applied to other entities, as a property or a function, to add some additional capabilities. 
 - You can assign a default value to public property, but, you should never change the value of public property in the component itself. The purpose of this property is to be the public API of the component, so, only the parent component should set or change its value.

###### Parent Component
```html
ParentComponent.html

<template>
<c-child-l-w-c  datesend="Got parent value"></c-child-l-w-c>
</template>
```
###### Child Component.Js
```javaScript
ChildLWC.js

import { LightningElement, api } from 'lwc';
export default class ChildLWC extends LightningElement {
     @api datasend;
}
```
##### Call a method in child from parent 
```javaScript
/* ChildComponent.js */

import { LightningElement, api } from "lwc";
export default class ChildComponent extends LightningElement {
  @api
  callchildmethod(param1) {
    // Do whatever...
    return "Finished!";
  }
}

/* ParentComponent.js */

import { LightningElement } from 'lwc';
export default class ParentComponent extends LightningElement {
    const returnValue = this.template.querySelector('c-child-component').callchildmethod('My param');
}
```
---
## Child-to-Parent Communication
#### Details:
 - Data must be passed up using Events. Events are just standard JavaScript events that we fire from the child component and listen to the parent.
 - Events are created using the Event or CustomEvent standard JavaScript classes.
 - The only difference between them is that the CustomEvent class will allow you to store information in its detail property and thus transmit that information to the listeners of the event. Then, you can make an event target dispatch the created event invoking the ```dispatchEvent``` standard method.

###### Parent.html
```html
<template>
<c-child-l-w-c onchild={haldleChild}></c-child-l-w-c>
</template>
```
###### Parent.js
```javaScript
import { LightningElement } from "lwc";
export default class ParentLWC extends LightningElement {
  haldleChild(event) {
    console.log(event.detail.key1);
  }
}
```
###### Child.html
```html
<template>
<a onclick={clickbutton}>hello child</a>
</template>
```
###### Child.js
```javaScript
import { LightningElement, api } from "lwc";
export default class ChildLWC extends LightningElement {
  clickbutton() {
    const event = new CustomEvent("child", {
      // detail contains only primitives
      detail: { key1: "ranbir", key2: "Das" },
    });
    this.dispatchEvent(event);
  }
}
```

---
## Communication between standalone components
#### Details:
https://developer.salesforce.com/docs/component-library/documentation/en/lwc/lwc.use_message_channel

---
References:
 - https://medium.com/salesforce-champion/lwc-way-to-pass-the-data-between-component-parent-to-child-and-child-to-parent-component-6d8070ef4185
 - https://salesforcediaries.com/2019/07/24/lwc-communication-part-1-passing-data-from-parent-to-child-component/
