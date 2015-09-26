All attributtes are by default handled by the inherited MVCObject and string attributtes would be present on the final DOM.

```typescript
var view = new mz.widget.InlineTemplate(`<div class="a"></div>`);



view.get('class') == "a"



view.set('class', 'b') 
//would be rendered as <div class="b" />



// BUT!
view.set('style', 'color:red');
// would be rendered as <div class="b" /> 
// and not <div class="b" style="color:red" />
// because "style" attr was not present when the template was made



// AND!
view.attr('style', 'color:red');
// would be rendered as <div class="b" style="color:red" />

```

## Components attrs

In this example we are passing "icon" attr to the component "fa"

```typescript
    @mz.Widget.RegisterComponent("fa")
    export class Fa extends mz.Widget {
        /// <fa icon="check" />
        constructor(rootNode, attr, children, extraTemplateParams, parentComponent, scope) {
            super(rootNode, attr, children, extraTemplateParams, parentComponent, scope);
            if(attr['icon'])
              this.DOM.addClass("fa fa-" + attr['icon']);
        }
    }

var view = new mz.widget.InlineTemplate(`
  <div> 
    <h1><fa icon="check" /> Sección 2</h1>
  </div>
`);

view.appendTo("body");
```

## Change detection

We can detect changes in attributtes

```typescript

    // first, we register the component
    @mz.Widget.RegisterComponent("fa")
    export class Fa extends mz.Widget {
        // since Widget extends mz.MVCObject, 
        // all  xxx_changed  events are also redirected to the  xxx_changed  method
        icon_changed(iconAttr: string, prevIconAttr: string) {
            if (prevIconAttr) this.DOM.removeClass("fa-" + prevIconAttr);
            this.DOM.addClass("fa fa-" + iconAttr);
        }
    }

// lets create a instance of a widget using our <fa> component
var view = new mz.widget.InlineTemplate(
  `<h1><fa icon="{outsideIcon}" /> Sección 2</h1></div>`
);

// now we change the 'outsideIcon' prop of our view
// On the <fa icon="{outsideIcon}" /> an expression was used in the 'icon' attr.
// that expression will redirect our change directly to the 
// "icon" attr of the component <fa>
// and then the icon would be changed
view.set('outsideIcon', 'check');

setTimeout(() => view.set('outsideIcon', 'map'), 5000);
```
