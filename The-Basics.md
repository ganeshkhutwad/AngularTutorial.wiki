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

### Two way data binding
[()] syntax
* with two way data binding, we combine property and event bindings.

`<input type="text" class="form-control" [(ngModel)]="serverName">`

### Understanding Directives
* Directives are instructions in the DOM!
Example:
<p appTurnGreen>Receives a green background!</p>

@Directive({
    selector: '[appTurnGreen]'
})
export class TurnGreenDirective { ... }

### Using ngIf and else to Output Data Conditionally (Structural Directive)
`<p *ngIf="serverCreated; else noServer">Server was created, server name is {{serverName }}</p><ng-template #noServer><p>No Server was created!</p></ng-template>`

### Styling elements dynamically with ngStyle (attribute directive)
`<p [ngStyle]="{backgroundColor: getColor()}">{{ 'Server' }} with ID {{ serverId }} is {{ getServerStatus() }}</p>`

### Styling elements dynamically with ngClass (attribute directive)
`<p [ngClass]="{online: serverStatus === 'online'}">{{ 'Server' }} with ID {{ serverId }} is {{ getServerStatus() }}</p>`

### ngFor
`<div *ngFor="let server of servers; let i = index">{{ i + ' ' + server }}</div>`


