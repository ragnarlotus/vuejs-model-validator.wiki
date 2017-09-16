# Custom validation
To create a custom validator just give any non existing name and define it as a function that receives three parameters, current vue component, the value to check, and a callback with a string message of error or empty if success, to be called when validation ends.

```js
data() {
   return {
      fullName: null
   };
},

validations: {
   fullName: {
      required: true,
      nameValid: (vm, value, callback) => {
         let error;

         if (value.indexOf(' ') === -1) {
           error = 'Use first and last name';
         }

         callback(error);
      };
   }
}
```