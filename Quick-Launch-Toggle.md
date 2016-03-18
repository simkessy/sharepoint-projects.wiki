```

// the semi-colon before function invocation is a safety net against concatenated
// scripts and/or other plugins which may not be closed properly.
;(function ( $, window, document, undefined ) {

    // undefined is used here as the undefined global variable in ECMAScript 3 is
    // mutable (ie. it can be changed by someone else). undefined isn't really being
    // passed in so we can ensure the value of it is truly undefined. In ES5, undefined
    // can no longer be modified.

    // window and document are passed through as local variable rather than global
    // as this (slightly) quickens the resolution process and can be more efficiently
    // minified (especially when both are regularly referenced in your plugin).

    // Create the defaults once
    var pluginName = "quicklaunchHide",
        defaults = {
            collapseImage: '/_layouts/1033/images/calprev.png',
            expandImage: '/_layouts/1033/images/calnext.png',
            prependLocation: '.s4-tn',
            mainDiv: '.s4-ca',			                
            leftMargin: 0,	
            hideOnDefault: false,   
            allowCookie: true,
            cookieName: 'quicklaunchStatus',                      
        },
        constants = {
        	buttonClass: 'min',
        	mainMargin: 0,
        };

    // The actual plugin constructor
    function Plugin( element, options ) {
        this.element = element;

        // jQuery has an extend method which merges the contents of two or
        // more objects, storing the result in the first object. The first object
        // is generally empty as we don't want to alter the default options for
        // future instances of the plugin
        this.options = $.extend( {}, defaults, options, constants);

        this._defaults = defaults;
        this._name = pluginName;

        this.init();
    }

    Plugin.prototype = {

        init: function() {
            // Place initialization logic here

            //Configure Default Main Margin
			this.options.mainMargin = $(this.options.mainDiv).css('margin-left');			
            this.setupDefaults(this.element, this.options);   			
        },
        setupDefaults: function(el, options) {
        
        
			var cookieValue = getCookie(options.cookieName);        
        
			$(options.prependLocation).prepend('<a class=\'' + options.buttonClass + '\' style=\'float:left; padding:2px;\'><img src=\' '+ options.collapseImage +'\'/></a>');	
		  	$("." + options.buttonClass).click(function(){
				toggleQuicklaunch(el,options);	
				if(options.allowCookie)
				{					
					setCookie(options.cookieName, $(el).is(":visible"), 1);				 	
				}
		  	});	        
		  			
			if(cookieValue!=null && cookieValue!="")
			{
				//If Cookie is set to false (i.e. you should hide the quicklaunch) then toggle otherwise leave as default.
				if(cookieValue === "false")
				{
	            	toggleQuicklaunch (el, options); 
				}
			}
			else
			{
				//If Not set need to check status of element and if default should be set.
	            if(options.hideOnDefault)
	            {
	            	toggleQuicklaunch (el, options); 
				}   				
			}	
			if(options.allowCookie === false)
			{								
		  		deleteCookie(options.cookieName);
		  	}
        },
    };
    
    toggleQuicklaunch = function(el,options)
    {
		//Toggle the Element Selected
	  	$(el).toggle();
	  	//Configure Margins
	  	$(el).is(":visible") ? $(options.mainDiv).css('margin-left',options.mainMargin) :  $(options.mainDiv).css('margin-left',options.leftMargin);
		$(el).is(":visible") ? $("." + options.buttonClass).children().attr('src',options.collapseImage) : $("." + options.buttonClass).children().attr('src',options.expandImage);			
    }
    
	setCookie = function(name,value,days) 
	{
	    if (days) {
	        var date = new Date();
	        date.setTime(date.getTime()+(days*24*60*60*1000));
	        var expires = "; expires="+date.toGMTString();
	    }
	    else var expires = "";
	    document.cookie = name+"="+value+expires+"; path=/";
	}
	
	getCookie = function(name) 
	{
	    var nameEQ = name + "=";
	    var ca = document.cookie.split(';');
	    for(var i=0;i < ca.length;i++) {
	        var c = ca[i];
	        while (c.charAt(0)==' ') c = c.substring(1,c.length);
	        if (c.indexOf(nameEQ) == 0) return c.substring(nameEQ.length,c.length);
	    }
	    return null;
	}
	
	deleteCookie = function(name) {
	    setCookie(name,"",-1);
	}
   

    // A really lightweight plugin wrapper around the constructor,
    // preventing against multiple instantiations
    $.fn[pluginName] = function ( options ) {
        return this.each(function () {
            if (!$.data(this, "plugin_" + pluginName)) {
                $.data(this, "plugin_" + pluginName, new Plugin( this, options ));
            }
        });
    };

})( jQuery, window, document );

    $(document).ready(function() {
        $('#s4-leftpanel').quicklaunchHide({
            collapseImage: '/_layouts/1033/images/calprev.png',
            expandImage: '/_layouts/1033/images/calnext.png',
            prependLocation: '.s4-tn',
            mainDiv: '.s4-ca',                          
            leftMargin: 0,  
            hideOnDefault: false,   
            allowCookie: true,
            cookieName: 'quicklaunchStatus'        
        });
    });
```