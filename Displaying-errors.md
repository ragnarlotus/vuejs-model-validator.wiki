Just use the same path of data based on $vmv. For example:
```js
$vmv.user.email.$error
```

$error can be evaluated as truthy or falsy so is very confortable to know if there is an error and to display it.