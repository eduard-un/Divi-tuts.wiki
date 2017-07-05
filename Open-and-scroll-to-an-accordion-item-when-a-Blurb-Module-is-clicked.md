## User case:
Clicking on a Blurb Module, will scroll to an accordion element and open it.

## Preparation:
- each blurb module should have a css class of `wpc-blurb`
- the accordion element should have a CSS Id of `wpc-acc`

In **Divi ➟ Theme Options ➟ Integration tab ➟ Add code to the < head > of your blog**: add this Js code:
```js
(function($) {
	$(document).ready(function() {
		var blurbLink = $('.wpc-blurb a'),
			adminbarHeight = !$('body').hasClass('logged-in') ? $('#adminbar').height() : 0,
			topbarheight = $('#top-header').lenght ? $('#top-header').height() : 0,
		blurbLink.each(function(){
			$(this).click(function(){
				var index = parseInt($(this).parent().parent().parent().attr('class').match(/\d+/g), 10);
				$('#wpc-acc .et_pb_accordion_item_'+index+' .et_pb_toggle_title').click();

				setTimeout(function(){
					var maineheaderheight = $('#main-header').height(),
						scrolloffset = adminbarHeight + topbarheight + maineheaderheight,
						itemHeight = $('#wpc-acc .et_pb_accordion_item_'+index).outerHeight(),
						offset = scrolloffset + itemHeight;
					$("html, body").animate({ scrollTop: $('#wpc-acc .et_pb_accordion_item_'+index).offset().top - offset }, 1000);
				},500);
			});
		});
	});
})(jQuery)
```

Don't forget to wrap the above Js code into `<script></script>`.

Demo page: [Open and scroll to an accordion](http://divi.wordpress-corner.com/duoo/)