#### Offline-Client
* `ucty.bin` (integrated offline map and display code)
* `http://$server/ucty-online.js` (can access the `OSM API` and provide a big map)

##### Communication between offline and online code
`ucty.bin` could `XHR` the online code and then `eval` it. Yes, `eval` is evil and everything, but then it would run in the same namespace as `ucty.js` without any additional code.

Online code calls offline functions, where it makes sense - and vice versa.

#### Online-Client (second device, that followed the `QR`)
* `ucty.js` and `ucty-online.js` uglyfied into one JS script
* glue code that only displays the coordinates when clicking somewhere