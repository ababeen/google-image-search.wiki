Ababeen Image Search API v1.0 - the modest alternative to deprecated Google Image Search API.

The api.ababeen.com  Search API enables developers to embed image  search results in applications or websites using JSON. Add search functionality to a website, create unique consumer or enterprise apps, or develop new  site.

Get Started

api version 1.0

url: http://api.ababeen.com/api/images.php?q=tiger (default 10 result)

http://api.ababeen.com/api/images.php?q=tiger&count=100 (maximum 100 results)

http://api.ababeen.com/api/images.php?q=tiger&preview=true

http://api.ababeen.com/api/images.php?q=tiger&preview=true&count=100

 

 

sample code:
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.5.2/jquery.min.js"></script>
<script>
$(document).ready(function() {
$.ajax({
url: “http://api.ababeen.com/api/images.php?q=tiger",
success: function(data) {

if ($.type(“data") == “string") {
data = $.parseJSON(data);

}
var elem = “";
$.each(data, function(index, value) {
document.write('<div>’ + index + '<br/><a href="#"><img src ="' + value.tbUrl + '"></a><br/></div>’);
var str = JSON.stringify(value);
str = JSON.stringify(value, null, 4); // (Optional) beautiful indented output.
document.write(str); // Logs output to dev tools console.
});
},
error: function(jqXHR, textStatus, errorThrown) {
alert(“You can not send Cross Domain AJAX requests : " + errorThrown);
}
});
});
</script>

Edit unofficial google image search
About
api.ababeen.com is a open source team to introduce  api for all social information. please help us to build strong open source api





sample code:

<script src=”http://ajax.googleapis.com/ajax/libs/jquery/1.5.2/jquery.min.js”></script>
<script>
$(document).ready(function() {
$.ajax({
url: “http://api.ababeen.com/api/images.php?q=tiger”,success: function(data) {if ($.type(“data”) == “string”) {
data = $.parseJSON(data);}
var elem = “”;
$.each(data, function(index, value) {
document.write(‘<div>’ + index + ‘<br/><a href=”#”><img src =”‘ + value.tbUrl + ‘”></a><br/></div>’);
var str = JSON.stringify(value);
str = JSON.stringify(value, null, 4); // (Optional) beautiful indented output.
document.write(str); // Logs output to dev tools console.
});
},
error: function(jqXHR, textStatus, errorThrown) {
alert(“You can not send Cross Domain AJAX requests : ” + errorThrown);
}
});
});
</script>
PHP integration 

<?php
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, “http://api.ababeen.com/api/images.php?q=laptop”);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, TRUE);

$result = curl_exec($ch);

curl_close($ch);
$result = json_decode($result, true);
print_r($result[0]);

echo “———————“;

echo $result[0][“originalContextUrl”];
?>


contact: ababeen135@gmail.com / admin@ababeen.com