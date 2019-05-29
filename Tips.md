# Tips

This is general tips on how to do things that WebJEA doesn't currently support.

## Adding a password field.
Sometimes you want to add a password field.  You only have to add a small bit to startup.js

### startup.js
Replace FieldName with the name of the variable **in both places**
```js
<script>
$(function() {
   $('#psparam_FieldName').clone().attr('type','password').insertAfter('#psparam_FieldName').prev().remove();
});
</script>
```

