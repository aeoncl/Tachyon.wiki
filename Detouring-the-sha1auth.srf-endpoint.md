# Intro

The _/ppsercure/sha1auth.srf_ endpoint is called by WLM to make sure the url you want to access is authorized by Microsoft.

It takes as body an encoded string with multiple fields like token=blablablabla&ru=http://redirect-url&etc...

If it's authorized, the server is gonna answer with a Location header and a 302 Found status code, this will cause a redirection to the desired URL.



