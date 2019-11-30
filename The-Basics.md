### Working with Component Templates
* template - we have specify html in string or template string format.
* templateUrl - specify file name.

### Working with Component Styles
* styles - define array of strings with styles
* styleUrls - array of style files.

### What is data binding?
* Data binding = communication
Communication between business logic and template.

### Output Data - Business logic to template
* string interpolation ({{ data }})
* property binding ([property]="data")

### React to user events
* event binding ((event)="expression")

### Combination of both
* Two-way data binding ([(ngModel)]="data")

### String Interpolation
{{ }}

### Property Binding
[property]="expression"

### Property Binding vs String Interpolation
- to print use string interpolation
- to show content based on some attributes use property binding

### Event Binding
### Bindable Properties and Events
### Passing and Using Data with Event Binding

server.component.html
`<label>Server Name</label>
<input
  type="text"
  class="form-control"
  (input)="onUpdateServerName($event)"
>
<p>{{ serverName }}</p>
<button class="btn btn-primary" [disabled]="!allowNewServer" (click)="onCreateServer()">Add Server</button>
<p>{{ 'Server' }} with ID {{ serverId }} is {{ getServerStatus() }}</p>
<p [innerText]="allowNewServer"></p>
<p>{{ serverCreationStatus }}</p>`

server.component.ts
`
import { Component } from '@angular/core';

@Component({
  selector: 'app-server',
  templateUrl: './server.component.html'
})
export class ServerComponent {
  serverId: number = 10;
  serverStatus: string = 'offline';
  allowNewServer = false;
  serverCreationStatus = 'No server was created!';
  serverName = '';
  
  constructor() {
    setTimeout(() =>{
      this.allowNewServer = true;
    }, 2000)
  }
  getServerStatus() {
    return this.serverStatus;
  }

  onCreateServer() {
    this.serverCreationStatus = 'Server was created';
  }

  onUpdateServerName(event: Event) {
    this.serverName = (<HTMLInputElement>event.target).value;
  }
}
`