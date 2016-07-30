#Known issues

## Tab index is not working

the "data-tabindex" attribute offered by the [google api](https://developers.google.com/recaptcha/docs/display#render_param) doesn't seem to work.

Use this [workaround](http://stackoverflow.com/a/28637691/6524718), from [Alexander O'Mara](http://stackoverflow.com/users/3155639/alexander-omara), to fix it:
```html
<script>
//Loop over the .g-recaptcha wrapper elements.
Array.prototype.forEach.call(document.getElementsByClassName('g-recaptcha'), function(element) {
    //Add a load event listener to each wrapper, using capture.
    element.addEventListener('load', function(e) {
        //Get the data-tabindex attribute value from the wrapper.
        var tabindex = e.currentTarget.getAttribute('data-tabindex');
        //Check if the attribute is set.
        if (tabindex) {
            //Set the tabIndex on the iframe.
            e.target.tabIndex = tabindex;
        }
    }, true);
});
</script>
```