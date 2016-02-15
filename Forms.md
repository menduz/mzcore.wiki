# mz-model attribute

The `mz-model` attribute binds the `@mz.MVCObject.proxy value: any` property of a widget to a main component's property by name.

Example:

```typescript

@mz.Widget.Template(`
<div>
  <input mz-model="name" /> 
  <div>Hi: {this.name}</div>
</div>
`)
class Example extends mz.widgets.BasePagelet {
  @mz.MVCObject.proxy
  name: string;

  constructor(){
    super();
    this.name = 'Your name';
  }
}

```

# &lt;input&gt; component

