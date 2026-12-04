- why can't we write backend code in frontend?
	1. Secuirity reasons: cors / browser secuirity
	2. cannot call external apis
	3. Databases (database driver are build to support environments that can handle socket connections, handle binary data and maintain persistent connections which browsers cannot) even if browsers were each user would need to open their own connections to database ultimately overwhelming the database server (connection pooling)
	4. computing power (the user's device might not have enough computing power to handle the business logic and the device might break because of the load)
	
# Understanding Http for backend engineers:
1. stateless: 
	1. no memory of past interactions
	2. each http request carries all the necessary informations for the server to process it (headers, cookies, authentication tokens etc)
	3. the client need to send authentication cookies for the server to know which user is sending the request trying to acessing a data (because of the statelessness nature of the server it does not remember anything)
	4. benefits:
		1. simplicity (the server does not require to store additional information and complexity)
		2. scalabity (no single server need to track of any session)
2. client-server model
	1. the client is responsible to provide all the information needed by the server
	2. ==http protocol states that communication is always initiated by the client==
	3. http uses TCP (tcp is more reliable than udp so http uses that so that no packets get lost while transporting)
	4. as a backend engineer we mostly deal with Application layer (layer 7)
	![[Pasted image 20261203120519.png]] 
	![[Pasted image 20261203121043.png]] 
	5. Types of headers:
		1. Request headers:
			- Send by the client to the server to provide some info for the request itself
				- User agent: who is sending like a browser or postman
				- Authorization: bearer token (identify the user)
				- cookie
				- accept: provides info like what kind of content we are expecting
		2. General headers:
			- Use in both request and response
				- Date
				- cache-control
				- connection: like to keep the connection alive or close it
		3. Representation Headers:
			- Primarily deals with the representation of the resource (ensures the client and the server knows how to interpret the request or the response)
				- content-type
				- content-length
				- content-encoding
				- etag: unique identifier (mostly used for caching)
		4. Secuirity headers:
			- Used to enhance the secuirity of the request and the response
				- HSTS: 
				- CSP: restricts the sources from which the javascripts, images and other files can be loaded helping cross-site scripting attack
				- x-frame-options
				- x-content-type-options
				- set-cookie
	6. HTTP methods:
		A method represents the intent of the interaction
		1. GET
		2. POST
		3. PUT
		4. PATCH
		5. DELETE