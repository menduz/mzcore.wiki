Sometimes you will target an element within the template. 

Ex: we want to create a Raphael view inside our template.

```typescript
class Profile extends mz.widgets.BasePagelet /* which also extends mz.Widget */ {
  namedDiv: mz.Widget;

  constructor(){
    this.startComponent `
      <div name="namedDiv">
        <button onclick="{this.someAction}">Hello world!</button>
        <div class="raphael" />
      </div>
    `;

    // please, don't modify the view using code
    this.namedDiv.DOM.css({ backgroundColor: 'red' }); 
  }

  someAction(){
    // targeting Raphael to a div
    var raphael = new Raphael(this.find('.raphael')[0]);
  }
}
```