SETUP (05/10/2016):

Inside `<head> ... </head>` tags:

    <script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
    <script src="//maps.google.com/maps/api/js"></script>
    <script src="http://YOURWEBSITEORIP/geotext-1.0.min.js"></script>
    <script src="http://YOURWEBSITEORIP/000/geotext-1.0.js"></script>

Between `<body> ... </body>` tags:

    <input name="city" class="geotext[city]" />
    <input name="state" class="geotext[state]" />
    <input name="zip" class="geotext[zip]" />
    <input name="country" class="geotext[country]" />

Just before `</body>` tag:

    <script>
    jQuery(function() { 
    new GeoText();  
    });
    </script>