@Input
@Input decorator binds a property within one component (child component) to receive a value from another component (parent component). This is one way communication from parent to child. The component property should be annotated with @Input decorator to act as input property. A component can receive a value from another component using component property binding. Now we will see how to use @Input. It can be annotated at any type of property such as number, string, array or user defined class. To use alias for the binding property name we need to assign an alias name as @Input(alias). 
Find the use of @Input with string data type.
@Input() 
ctMsg : string;  Now find array data type with @Input decorator. Here we are aliasing the property name. In the component property binding, alias name ctArray will be used.
@Input('ctArray')
myctArray : Array<string>  Now find @Input decorator with a property of user defined class type.
@Input('stdLeader')
myStdLeader : Student;	 

@Output
@Output decorator binds a property of a component to send data from one component (child component) to calling component (parent component). This is one way communication from child to parent component. @Output binds a property of the type of angular EventEmitter class. This property name becomes custom event name for calling component. @Output decorator can also alias the property name as @Output(alias) and now this alias name will be used in custom event binding in calling component. 
Find the @Output decorator using aliasing.
@Output('addStudentEvent') 
addStdEvent = new EventEmitter<Student>(); In the above code snippet addStudentEvent will become custom event name. Now find @Output decorator without aliasing.
@Output() 
sendMsgEvent = new EventEmitter<string>();	 Here sendMsgEvent will be custom event name.
Aliasing Input and Output properties
@Input and @Output decorate input and output properties. @Input can alias input property name and @Output can alias output property name. 
1. Aliasing input property using @Input 
To alias input property use an alias as @Input(alias). Find code snippet.
<child-two [stdLeader] = "stdLeaderObj"> </child-two> Here we are doing property binding. stdLeaderObj is the property of parent component. stdLeader is the alias of child component property. Now find the below ode snippet.
@Input('stdLeader')
myStdLeader : Student;	 What we achieve that stdLeader is the alias of myStdLeader property. 
2. Aliasing output property using @Output 
To alias output property use alias as @Output(alias). Find the custom event binding as below.
<child-two (addNumberEvent) = "printSum($event)" > </child-two>  Here addNumberEvent is a custom event name. When this event will invoke, printSum() method will be executed. Now find the code snippet.
@Output('addNumberEvent') 
addNumEvent = new EventEmitter<number>();	 What we achieve here is that addNumberEvent is the alias of addNumEvent.