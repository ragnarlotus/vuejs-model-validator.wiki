First you need to import the mixin and then add it to your vue component.

Then just create an object in the component named "validations" imitating the data structure, with an object with the validators as value.

The included validators are:

* Check the type of value (`Example -> type: 'email'`)

  > type: (String) ['boolean', 'nombre', 'integer', 'float', 'string', 'url', 'email', 'date']

* Check if value is empty (`Example -> required: true`)

  > required: (Boolean)

* Check the value against regular expression (`Example -> regexp: /^[0-9]$/`)

  > regexp: (RegExp)

* Check if value is greater than the number specified (`Example -> min: 5`)

  > min: (Number)

* Check if value is less than the number specified (`Example -> max: 99`)

  > max: (Number)

* Check if value lengh is greater than the number specified (`Example -> minlen: 6`)

  > minlen: (Number)

* Check if value lengh is less than the number specified (`Example -> maxlen: 24`)

  > maxlen: (Number)

* Check if value lengh is exactly the number specified (`Example -> required: 9`)

  > length: (Number)

* Check if value equals another value (`Example -> equals: 'user.passwordRepeat'`)

  > equals: (String)

* Check if value is one of an array (`Example -> isin: ['house', 'car', 'tree', 'clouds']`)

  > isin: (Array)

## Example of usage:
```js
<script>
   import vmv from 'vuejs-model-validator';

   export default {
      mixins: [ vmv ],

      data() {
         return {
            login: {
               email: null,
               password: null
            },

            register: {
               alias: null,
               email: null,
               password: null,
               passwordRepeat: null
            }
         };
      },

      validations: {
         login: {
            email: { required: true, type: 'email' },
            password: { required: true, minlen: config.user.minPasswordLength },
         },

         register: {
            alias: { required: true, minlen: 5, checkAlias: (vm, alias) => {
               return vm.$http.post('/users/check/alias', { alias: alias });
            }},
            email: { required: true, type: 'email', checkEmail: (vm, email) => {
               return vm.$http.post('/users/check/email', { email: email });
            }},
            password: { required: true, minlen: 5 },
            passwordRepeat: { required: true, equals: 'register.password' }
         }
      }
   }
</script>
```