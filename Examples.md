These are several Command examples you can use as reference or template to create your own:

Lets register two commands: one to show a notification with the sum of two numbers, and another to log on the console the user input (except for the command), but only available for ASSISTANT and GAMEMASTER roles.

## Sum
```js

let { api } = game.modules.get('commander')
api.register({
    name: "sum",
    namespace: "myCommands",
    schema: "sum $a $b", // this is what you write to use this command, replacing $a and $b for numbers
    args: [
        { name: "a", type: "number" },
        { name: "b", type: "number" },
    ],
    handler: ({a, b}) => { // param names need to match the names or the args[]
      ui.notifications?.info("the sum is "+(a+b))
    }
})
// you can now open the command-line and type "sum 3 5" or..
api.execute("sum 3 5");
```

## LogInput
```js
let { api, helpers } = game.modules.get('commander')
api.register({
    name: "logInput",
    namespace: "myCommands",
    schema: "logInput $text $args", // remember RAW arguments last.
    args: [
        { name: "text", type: "string" },
        { name: "args", type: "raw" },
    ],
    allow: helpers.hasRole('ASSISTANT'), // we use a helper to define the allow function
    handler: ({text, args}) => { 
      console.log(`The text argument is: ${text}`)
      console.log(args)
    }
})
// you can now open the command-line and type, or..
api.execute(`logInput "this is a string with spaces" 123 .456 " asdas" !#$%^&*()`);
```