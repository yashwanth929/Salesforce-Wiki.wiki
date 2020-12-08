### Credits
- https://newstechnologystuff.com/salesforce-interview-questions/lightning-web-components-interview-questions/

***

# Contents
* [What is LWC](#What-is-LWC)
* [File structure of Lightning Web Components](#File-structure-of-Lightning-Web-Components)
* [Display components HTML conditionally](#Display-components-HTML-conditionally)
* [How we can bind data in LWC](#Data-binding-in-LWC)
* [How we can pass data from HTML to JS controller?](#How-we-can-pass-data-from-HTML-to-JS-controller?)
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )



### What is LWC
- Lightning Web Components uses core Web Components standards and provides only what’s necessary to perform well in browsers supported by Salesforce. Because it’s built on code that runs natively in browsers, Lightning Web Components is lightweight and delivers exceptional performance. Most of the code we write is standard JavaScript and HTML.

### File structure of Lightning Web Components
  - myComponent folder
  - myComponent.html
  - myComponent.js
  - myComponent.js-meta.xml
  - myComponent.css
  - myComponent.svg

  - #### The folder and its files must follow these naming rules.
    - Can’t contain a hyphen (dash)
    - Must begin with a lowercase letter
    - Can’t include whitespace
    - contain only alphanumeric or underscore characters
    - Can’t end with an underscore
    - Must be unique in the namespace
    - Can’t contain two consecutive underscores

### Display components HTML conditionally
  - To render HTML conditionally, add the if:true|false directive to a nested <template> tag that encloses the conditional content.

### Data binding in LWC
  - In the template, surround the property with curly braces, {property}. To compute a value for the property, use a JavaScript getter in the JavaScript class, get property(){}. In the template, the property can be a JavaScript identifier (for example, person) or dot notation that accesses a property from an object (person.firstName). 
  - ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) LWC doesn’t allow computed expressions like a person[2].name[‘John’]
  - ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Don’t add spaces around the property, for example, { data } is not valid HTML.

     ```javascript
      <!-- hello.html -->
      <template>
          Hello, {greeting}!
      </template>
      // hello.js
      import { LightningElement } from 'lwc';

      export default class Hello extends LightningElement {
          greeting = 'World';
      }
      ```
### How we can pass data from HTML to JS controller?
  - We can use the onchange attribute to listen for a change to its value. When the value changes, the handleChange function in the JavaScript file executes. Notice that to bind the handleChange function to the template, we use the same syntax, {handleChange}
  - ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+) We can use same eventHandler with multiple fields as well.
     ```javascript
     <!-- helloBinding.html -->
     <template>
         <p>Hello, {greeting}!</p>
         <lightning-input label="Name" value={greeting} onchange={handleChange}></lightning-input>
     </template>
     // helloBinding.js
     import { LightningElement } from 'lwc';

     export default class HelloBinding extends LightningElement {
         greeting = 'World';

         handleChange(event) {
             this.greeting = event.target.value;
         }
     }
     ```













