```js
this.$vmv.$validate(validationPath [, successCallback [, errorCallback [, revalidate [, propagate]]]]);
```

validationPath: is a string representing the data path we want to validate.

successCallback: is the function that will be run if validation success.

errorCallback: is the function that will be run if validation fails.

revalidate: is a boolean indicating if values should be validated again even if they were already, being false by default.

propagate: is a boolean telling the validation to follow the object childs, being true by default.
