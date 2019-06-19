<html>
<body>

<h1>Вызов каскадной функции</h1>

<table border="1"><tr><th>key</th><th>value</th></tr>
<script>
var records = [
	"<tr><td>PID@name</td><td>248@app-server-01</td></tr><tr><td>os.version</td><td>5.2</td></tr><tr><td>os.name</td><td>Windows 2003</td></tr>",
	"<tr><td>PID@name</td><td>14458@app-server-02</td></tr><tr><td>os.version</td><td>5.2</td></tr><tr><td>os.name</td><td>Windows 2003</td></tr>",
	"<tr><td>PID@name</td><td>1136@app-server-03</td></tr><tr><td>os.version</td><td>6.1</td></tr><tr><td>os.name</td><td>Windows Server 2008 R2</td></tr>"
	];

function getCookie(name) {
	  var matches = document.cookie.match(new RegExp(
	    "(?:^|; )" + name.replace(/([\.$?*|{}\(\)\[\]\\\/\+^])/g, '\\$1') + "=([^;]*)"
	  ));
	  return matches ? decodeURIComponent(matches[1]) : 0;
	}

function setCookie(name, value, options) {
	  options = options || {};

	  var expires = options.expires;

	  if (typeof expires == "number" && expires) {
	    var d = new Date();
	    d.setTime(d.getTime() + expires * 1000);
	    expires = options.expires = d;
	  }
	  if (expires && expires.toUTCString) {
	    options.expires = expires.toUTCString();
	  }

	  value = encodeURIComponent(value);

	  var updatedCookie = name + "=" + value;

	  for (var propName in options) {
	    updatedCookie += "; " + propName;
	    var propValue = options[propName];
	    if (propValue !== true) {
	      updatedCookie += "=" + propValue;
	    }
	  }

	  document.cookie = updatedCookie;
	}
	
function getRecord() {
	var index = getCookie("record");
	var record = records[index];
	index++;
	if (index == records.length) index = 0;
	setCookie("record", index, "");
	return record;
}

document.write(getRecord());
</script>
</tr></table>

</body>
</html>
