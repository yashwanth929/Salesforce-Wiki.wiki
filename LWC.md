
### Credits
 - #### [LWC Developer Guide](https://developer.salesforce.com/docs/component-library/documentation/en/lwc/lwc.create_components_compose_intro)
- https://newstechnologystuff.com/salesforce-interview-questions/lightning-web-components-interview-questions/

***

# Contents
* [What is LWC](#What-is-LWC)
* [File structure of Lightning Web Components](#File-structure-of-Lightning-Web-Components)
* [Display components HTML conditionally](#Display-components-HTML-conditionally)
* [Binding data in LWC](#Data-binding-in-LWC)
* [Passing data from HTML to JS controller?](#How-we-can-pass-data-from-HTML-to-JS-controller?)
* [Display multiple templates ](#Can-we-display-multiple-templates)
* [Public properties in LWC](#public-properties-in-LWC )
* [ Connected Callback](#Connected-Callback-limitations-&-questions )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )
* [ ](# )

### Connected Callback limitations & questions
https://salesforcediaries.com/2019/12/13/connectedcallback-in-lightning-web-component/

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
### Can we display multiple templates
  - Yes we can, We can import multiple HTML templates and write business logic that renders them conditionally. This pattern is similar to the code splitting used in some JavaScript frameworks.

  - Create multiple HTML files in the component bundle. Import them all and add a condition in the render() method to return the correct template depending on the component’s state. The returned value from the render() method must be a template reference, which is the imported default export from an HTML file.

     ```javascript
     // MultipleTemplates.js

     import { LightningElement } from 'lwc';
     import templateOne from './templateOne.html';
     import templateTwo from './templateTwo.html';

     export default class MultipleTemplates extends LightningElement {

         templateOne = true;

         render() {
             return this.templateOne ? templateOne : templateTwo;
         }

         switchTemplate(){ 
             this.templateOne = this.templateOne === true ? false : true; 
         }
     } 
     ```

### Public properties in LWC
  - Public properties are reactive. 
  - If the value of a public property changes, the component rerenders. 
  - To expose a public property, decorate a field with @api. Public properties define the API for a component.









