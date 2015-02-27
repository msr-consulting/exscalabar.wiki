# EXSCALABAR

This is the github page for the UK Met Office EXSCALABAR instrument. This repository is intended for collaborative development with those not using subversion.

## Packages Required

The user interface relies heavily on the most recent versions of 
* [Bootstrap API](http://getbootstrap.com/getting-started/)
* [jQuery API](http://jquery.com/)
* [flot](http://www.flotcharts.org/)

jQuery is the foundation of both the flot and Bootstrap APIs and is used throughout to bind event handlers to UI elements and to make AJAX calls.  Bootstrap provides the seamless transition from larger to smaller screens while flot provides plotting capabilities.

## Browser Requirements

The user interface utilizes HTML5 elements that are not supported by older browsers.  This includes using local storage for storing certain parameters for refresh across multiple pages as well as arrays of data.  HTML5 is currently supported by 

* Safari 4.0+
* Firefox 3.5+
* Chrome 4.0+

There is no current intention to support earlier browsers.

## Storing Local Data

Local data is stored using the ```localStorage``` script

## AJAX