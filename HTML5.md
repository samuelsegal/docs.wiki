### Geolocation  
*** 
*  Get client current location  
 
```  
if (navigator.geolocation) {
					
// Get the user's current position
navigator.geolocation.getCurrentPosition(showPosition, showError, optn);
} else {
	alert('Geolocation is not supported in your browser');
}  
```  
*  Track client location  
```  
function startWatch(){
if (navigator.geolocation) {
	var optn = {
		enableHighAccuracy : true,
		timeout : Infinity,
		maximumAge : 0
	};
	watchId = navigator.geolocation.watchPosition(showPosition, showError, optn);
} else {
	alert('Geolocation is not supported in your browser');
}
}
function stopWatch() {
.	if (watchId) {
		navigator.geolocation.clearWatch(watchId);
		watchId = null;
	}
}  
```
[[Reference | http://www.sitepoint.com/html5-geolocation/]]  

