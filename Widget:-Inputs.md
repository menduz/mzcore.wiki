## Read input value

```typescript

@mz.Widget.Template(`
<div>
  <input type="int" onchange="{this.amountChanged}" class="the-input" />
  <button onclick="{this.sendElements}">Send {this.amount}</button>
</div>
`)
class MoneyWidget extends mz.widgets.BasePagelet {
  @mz.MVCObject.proxy
  amount: number;

  // programatically read
  sendElements(){
    this.amount = parseInt( this.find('.the-input').val() );
  }

  // event fired
  amountChanged(e: mz.IMZComponentEvent){
    this.amount = parseInt( e.$element.val() );
  }
}

```


## Using named elements

```typescript

@mz.Widget.Template(`
<div>
  <input type="int" onchange="{this.amountChanged}" />
  <button onclick="{this.sendElements}">Send {this.amount}</button>
</div>
`)
class MoneyWidget extends mz.widgets.BasePagelet {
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
  </select> 
  
  {this.selectedOption}
</div>
`)
class MoneyWidget extends mz.widgets.BasePagelet {
  @mz.MVCObject.proxy
  selectedOption: string;

  selectorChanged(){
    this.selectedOption = e.$element.val();
  }
}
```



## Populating selects using mz-repeat

```typescript

@mz.Widget.Template(`
<div>
  <mz-repeat onchange="{this.selectorChanged}" tag="select" list="{this.lista}">
    <option value="{scope.id}">{scope.name}</option>
  </mz-repeat> 

  {this.selectedOption}
</div>
`)
class MoneyWidget extends mz.widgets.BasePagelet {
  @mz.MVCObject.proxy
  selectedOption: string;

  @mz.MVCObject.proxy
  lista: mz.collection<any>;

  constructor(){
    super();
    this.lista = new mz.collection;
    this.addRange([
      { id: 1, name: 'First item' },
      { id: 2, name: 'Second item' },
      { id: 3, name: 'Third item' }
    ]);
  }

  selectorChanged(){
    this.selectedOption = e.$element.val();
  }
}
```