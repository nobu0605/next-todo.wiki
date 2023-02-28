I encountered CORS issue.  
I needed to change the request 'Content-Type' to application/x-www-form-urlencoded.  

> axios uses the application/json format by default, while jQuery uses application/x-www-form-urlencoded. 
https://github.com/axios/axios/issues/475#issuecomment-253968037