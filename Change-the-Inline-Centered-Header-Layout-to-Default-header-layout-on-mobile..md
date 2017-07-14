## User case

Sometimes the user will use **inline centered** header format on the desktop, but they will want to have the default mobile header layout. 

_You can use CSS code in order to achieve that, but here is a much simpler solution_

## Implement the JS code

In `Divi > Theme Options > Integration tab > Add code to the < head > of your blog:[/b]` add this JS code:
```html
<script>
(function($) {
	$(document).ready(function() {
		function changeHeader(){
			return window.innerWidth < 981 ? $('body').removeClass('et_header_style_split').addClass('et_header_style_left') : $('body').removeClass('et_header_style_left').addClass('et_header_style_split');
		}
		changeHeader();
	});
})(jQuery);
</script>