* Open node.js command line
* Install http-server: `npm install http-server -g`
* Navigate to folder containing static files: helloworld.html and test.txt
* Run `http-server` from this folder

_Starting up http-server, serving ./_
_Available on:_
_http://172.18.154.235:8080_
_http://192.168.1.67:8080_
_http://127.0.0.1:8080_

* Request static page
`http://127.0.0.1:8080/helloworld.html`
`http://127.0.0.1:8080/text.html`

_[Sat Jun 17 2017 23:36:34 GMT-0700 (Pacific Daylight Time)] "GET /test.txt" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/52.0.2743.116 Safari/537.36 Edge/15.15063"_


See https://www.sitepoint.com/serving-static-files-with-node-js/
