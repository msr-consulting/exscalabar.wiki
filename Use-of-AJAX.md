AJAX stands for asynchronous javascript and xml.

## Retrieving Data at Regular Intervals

In the ``$(document).ready()``, the the general.js file calls ``timer = setInterval(getData, 1000);`` where ``timer`` provides a reference for a timer on which we can control a regular interval to call the function ``getData()`` which looks like

```javascript

    function getData() {
	    $.getJSON(getURL('General/Data'), function(data) {
		    alert(data);
		    $("#connection").html("<div  class='alert alert-success connect' role='alert'>Connected</div>");
		
	    }).fail(function() {
		    $("#connection").html("<div  class='alert alert-danger connect' role='alert'><b>No Connection</b></div>");
		    clearInterval(timer);
	    });

    }
```

Here, we retrieve data formatted in the javascript object notation (JSON) style.  In the event that the system does not properly connect, the timer is stopped so that the UI does not continuously attempt to contact the server which is not present.  If the server is not present, this will be indicated in the sidebar using an alert box that will say "No Connect".

## Posting Data



