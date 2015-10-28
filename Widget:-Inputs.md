## Leer un input:

```typescript

@mz.Widget.Template(`
<div>
  <input type="int" onchange="{this.amountChanged}" />
  <button onclick="{this.sendElements}">Send {this.amount}</button>
</div>
`)
class MoneyWidget extend mz.widgets.BasePagelet {
  @mz.MVCObject.proxy
  amount: number;

  sendElements(){
   
  }

  amountChanged(e: mz.IMZComponentEvent){
    this.amount = parseInt(e.$element.val());
  }
}

```


## Using named elements to read and write values

```typescript

@mz.Widget.Template(`
<div>
  <input type="int" onchange="{this.amountChanged}" />
  <button onclick="{this.sendElements}">Send {this.amount}</button>
</div>
`)
class MoneyWidget extend mz.widgets.BasePagelet {
  @mz.MVCObject.proxy
  amount: number;

  theInput: mz.Widget;

  sendElements(){
   this.theInput.DOM.val(0);
  }

  amountChanged(){
    this.amount = parseInt( this.theInput.DOM.val() );
  }
}

```

## Reading a select's value

```typescript

@mz.Widget.Template(`
<div>
  <select onchange="{this.selectorChanged}">
    <option value="">- None -</option>
    <option value="1">First</option>
    <option value="2">Second</option>
  </select> {this.selectedOption}
</div>
`)
class MoneyWidget extend mz.widgets.BasePagelet {
  @mz.MVCObject.proxy
  selectedOption: string;

  selectorChanged(){
    this.amount = e.$element.val();
  }
}
```