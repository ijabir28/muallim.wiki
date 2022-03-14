React Design Principles-> https://reactjs.org/docs/design-principles.html  
Node.js Documention-> https://nodejs.org/en/docs/

***

## Naming Conventions:  
* Constants: **camelCase**  
* Functions: **camelCase**  
* Class: **PascalCase**  
* Files and Folder: **snake_case**  

## Folder Structure: 
UI and Business logic must be kept in separate files at all times.  
**Demo Structure:**

***

src  

> _actions
> > alert.actions.js <br>
> > index.js <br>

> _components
> > Alert.jsx <br>
> > Nav.jsx <br>
> > PrivateRoute.jsx <br>
> > index.js <br>

> _helpers
> > fetch-wrapper.js <br>
> > history.js <br>
> > index.js <br>

> _state
> > alert.js <br>
> > auth.js <br>
> > index.js <br>

App.jsx <br>
index.css <br>
index.js <br>

***


## Formatting and Indentation: 
Tabs are to be used for indentation.

## If Statement:  
`if(condition){  `  
    `statement;  `  
`}`

## Function:  
`<returnType> functionName (<type> param){  `  
    `statement;  `  
    `return _item;  `  
`}`    

## Test:  
`void main(){`  
   `test('description', () {`  
      `var _result = _callFunction();`  
         `expect(*_result.actual, *result.expected)`  
      `})`  
   `}`  


## Test (Asynchronous Fucntions):  
`void main(){`  

    `await _callFunction().then((value) => {`  
        `test('description', () async{`  
            `expect(*value.actual, *value.expected)`  
        `})     `  
    `})`  
`}`  

