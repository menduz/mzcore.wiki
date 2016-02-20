`mz.app.PageCoordinator` class provides a simple interface to make SPA with routing features.


# Basic example
The following example creates a simple page application with AMD modules on `modules` folder.

# Routes

- `index.html#` is resolved to `modules/index.ts`
- `index.html#messages` is resolved to `modules/messages.ts`
- `index.html#messages/:MessageID` is resolved to `modules/messages.ts`

File tree:  
>  `index.html`  
>  `modules/index.ts`  
>  `modules/messages.ts`  

## `index.html`

```html
<body>
  <div class="app">
    <nav>
       <a href="#">Index</a>
       <a href="#messages">Messages</a>
    </nav>
    <content><!-- Here goes the content of the selected page --></content>
  </div>

  <script src="mz.min.js"></script>
  <script>
    var app = new mz.app.PageCoordinator({
      templateSelector: '.app',
      
      pagesCollection: [ 
        {
          "name": "index",
          "module": "modules/index",
          "routes": [
              {
                  "name": "index",
                  "route": "" // href="#"
              }
            ]
        },
        {
          "name": "messages",
          "module": "modules/messages",
          "routes": [
              {
                  "name": "message_index", // routeHandler method
                  "route": "messages" // href="#messages"
              },
              {
                  "name": "message_read", // routeHandler method
                  "route": "messages/:MessageID" // href="#messages/1"
              }
          ]
        }
      ]
      // for code clarity, you can move this array to pages.json file
      //pages: 'pages.json'
    });
  </script> 
</body>
```

## `modules/index.ts`
```typescript

@Index.Tempate(`
<div>
  Hello world!
</div>
`)
class Index extends mz.app.Page { }

export = Index;

```

## `modules/messages.ts`
```typescript

interface IMessage {
  From: string;
  To: string
  Message: string;
  Date: Date;
  MessageID: number;
  Subject: string;
}

@Messages.Template(`
<div>
  <div style="position: absolute; top: 0; left: 0; bottom: 0; right: 0; background: white; z-index: 999" visible="{this.loading}">
    Loading...
  </div>

  <button onclick="{this.reloadMessages}">Reload messages</button>

  <mz-repeat tag="aside" list="{this.messages}">
    <a href="#messages/{scope.MessageID}>
      {scope.Subject}
    </a>
  </mz-repeat>

  <section visible="{this.currentMessage}">
    <h1>{this.currentMessage.Subject}</h1>
    <div>From: {this.currentMessage.From}</div>
    <div>To: {this.currentMessage.To}</div>
    <pre>{this.currentMessage.Message}</pre>
  </section>
</div>
`)
class Messages extends mz.app.Page {
  @Messages.proxy
  loading: boolean = false;

  @Messages.proxy
  messageCount: number = null;

  // where the messages will be stored
  @Messages.proxy
  messages: mz.Collection<IMessage>([], { key: "MessageID" });

  // message selected
  @Messages.proxy
  currentMessage: IMessage;

  @mz.app.RouteName() // routes defined on PageController
  message_index(){
    // reload messages
    this.reloadMessages();
    // then clear selected message
    this.currentMessage = null;
  }

  @mz.app.RouteName("message_read") // routes defined on PageController
  private reloadAndPickMessage(MessageID){
    // reload messages
    this.reloadMessages()
      .then(() => {
        // then pick one from the list
        this.currentMessage = this.messages.indexedGet(MessageID);
      });
  }

  reloadMessages(){
    // show the loading box
    this.loading = true;

    return mz.xr.get("@api/messages").then(res => {
      // patch local messages
      this.messages.mergeArray(res.data);

      // update messageCount
      this.messageCount = this.messages.length;

      // hide loading box
      this.loading = false;
    })
  }
}

export = Messages;

```