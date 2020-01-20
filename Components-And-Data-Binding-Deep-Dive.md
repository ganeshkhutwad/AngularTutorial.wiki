### Property and Event Binding Overview
* We need to pass data between multiple components.
* We need to be able to send data into a component or receive data, receive and event with our own custom components.
* We can use property and event binding not only on HTML elements and their native properties and events, we can also use it on directives as well as we can also use it on our own components and bind to our own custom properties and custom events.
* We can emit our own events.

### Binding Custom Properties
* By default all properties of components are only accessible inside that component only.
* If you want to allow parent component to be able to bind child's property, we need to add @Input() decorator to it.

<pre><code>@Input() element: any; - Child Component.

[element]="value" - Parent's View.
</code></pre>

### Assigning an Alias to Custom Properties
* You can pass an argument to @Input with the property name as you want to have it outside of this component.

<pre><code>@Input('srvElement') element: any;

<app-cokpit [srvElement]="value" />
</code></pre>
* Now, element will no longer work in parent component.

### Binding Custom Events
* We can emit own event.

<pre><code>
<app-cockpit (serverCreated)="onServerAdded($event)"></app-cockpit> - Parent's View
onServerAdded(serverData: any) { ... }

@Output() serverCreated = new EventEmitter<any>(); - Child Component.

this.serverCreated.emit(data);
</code></pre>

### Assigning an Alias to Custom Events
<pre><code>
<app-cockpit (sCreated)="onServerAdded($event)"></app-cockpit> - Parent's View
onServerAdded(serverData: any) { ... }

@Output('sCreated') serverCreated = new EventEmitter<any>(); - Child Component.

this.serverCreated.emit(data);
</code></pre>

### Understanding View Encapsulation
* Angular enforces style encapsulation.
* It kind of emulates the shadow DOM.]
* The shadow DOM is a technology not supported by all browsers where each element has its kind of own shadow DOM behind it, where you can assign styles to each element.
* That is the default behavior of view encapsulation in Angular.

##### Can we overwrite the Angular encapsulation?
* Yes, we can.

@component({
  ...
  **encapsulation:** viewEncapsulation.emulated|None|Native
})

* There are 3 modes for viewEncapsulation
  1. emulated (default)
  2. None - it removes view encapsulation.
  3. Native - it uses shadow dom technology but support only where those browsers support it.

### Using Local References in Templates
* To access DOM directly, we can use local reference.
* Local reference can be place on any HTML element.
`< input #serverNameInput/>`
* Here, serverNameInput will hold whole DOM for that input element.
* We can use this reference everywhere into the template and if you want to pass to TS code, we have to pass as parameter to any function call.

### Getting Access to the template and DOM with @ViewChild
<pre><code>@ViewChild('serverContentInput', {static: true}) serverContentInput: ElementRef
