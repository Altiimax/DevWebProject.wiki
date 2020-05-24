# Security <!-- omit in toc --> 

### Table of contents <!-- omit in toc -->
- [Security Analysis overview](#security-analysis-overview)
- [Security Implementation](#security-implementation)
  - [Data access Protection](#data-access-protection)
      - [Admin](#admin)
      - [Authenticated](#authenticated)
      - [Not Authenticated](#not-authenticated)
  - [Sensitive Data Protection](#sensitive-data-protection)
    - [Sensitive-Data encryption](#sensitive-data-encryption)
    - [HTTPS & Script-Transport-Policy](#https--script-transport-policy)
  - [Referrer-Policy](#referrer-policy)
  - [Feature-Policy](#feature-policy)
  - [Content-Security-Policy (CSP)](#content-security-policy-csp)
  - [X-Frame-Options & X-Content-Type-Options](#x-frame-options--x-content-type-options)
  
## Security Analysis overview 
Before we get into a more detailed explanation of what we did to improve the security of our website, here is a quick summary of a security analysis made on : https://securityheaders.com.

![security_summary](./img/secu_summary.png)

## Security Implementation

### Data access Protection
__What / why ?__ <br>
Not all our API-endpoints should be accessible for anyone. An un-registered user should for example not be able to make a `get` request of all users in the database or a `post` request for a tool. 
Some endpoints however should be accessible for anyone such as :
- sign-up (post request of user)
- sign-in (get request of user)
- search  (get public groups)
- ... 

Other API-endpoints should only be accessible by admin such as the `get` all users of the database! 

__Implementation__ 

##### Admin
The admin user has a specific username and password which should be sent with a `basic-auth` authorization header with the api-request. 

_example_ : only the admin user should be able to get access to a list of all users in the database, that endpoint has therefor a `IsAdminUser` permission class.
```py
# GET 127.0.0.1:8000/api/persons/
@permission_classes([IsAdminUser]) ############# PERMISSION
def list(self, request, *args, **kwargs):
    """" list all users """
    queryset = Persons.objects.all().order_by('lastName')
    serializer = personsSerializer(queryset, many=True)
    return Response(serializer.data)
```

##### Authenticated
To give access to a user on our API we used Jason-Web-Tokens (JWT). (what is a JWT? see [here](https://www.youtube.com/watch?v=7Q17ubqLfaM&t=133s))
JWT provides us with 2 useful features :

1. _Access control_
When a user signs in, if his email and password are correct, he receives a JWT token. From that moment, every api-request he makes must contain the following header :
`Authorization: JWT {token}`
  
_example_ : only authenticated users should be able to get access to the user-detail endpoint, that endpoint has therefor a `IsAuthenticated` permission class.
```py
# GET 127.0.0.1:8000/api/persons/1
@permission_classes([IsAuthenticated]) ############# PERMISSION
def retrieve(self, request,pk=None, *args, **kwargs):
    """" get a user profile by it's id """
    queryset = Persons.objects.filter(id_person=pk)
    serializer = personsSerializer(queryset, many=True)
    return Response(serializer.data)
```

1. _Safe login w/o password for a short period of time_
When a user signs in, the email address and the password are sent "in clear"** to the backend server, this is of course not ideal. Once the user has signed, he gets a JWT-token and will for every next visit to the website in the hour automatically be signed in with his JWT-token. After 1 hour, the JWT-token will be invalid and the user will have to sign-in manually. 

> ** In reality all the data is encrypted with `https` so the email and password are NOT sent in clear.

##### Not Authenticated
Everyone can make a some (limited) requests to our API without having to specify any Authorization header. (see [above](#Data-access-Protection) for example endpoints)

_example_ : user-login endpoint should be accessible for anyone, that endpoint has therefor a `AllowAny` permission class.
```py
# GET 127.0.0.1:8000/api/persons/login/?email=john.doe@gmail.com&pwd=testpwd1
@action(detail=False, methods=['get'])
@permission_classes([AllowAny])  ############# PERMISSION
def login(self, request, *args, **kwargs):
    """" authenticate user w/o token"""
    email = request.query_params.get('email')
    pwd = request.query_params.get('pwd')
    queryset = Persons.objects.filter(email=email)
    if queryset:
        user = queryset.get()
        if bcrypt.checkpw(pwd.encode('utf8'), user.password.encode('utf8')):
            user.token = self.create_token(user)
            queryset = set()
            queryset.add(user)
            serializer = personsLoginGetTokenSerializer(queryset,many=True)
            return Response(serializer.data)
        else:
            error = "wrong sign-in information for: %s"%(email)
            return Response({'error': error}, status=status.HTTP_404_NOT_FOUND)
    else:
        error = "wrong sign-in information for: %s"%(email)
        return Response({'error': error}, status=status.HTTP_404_NOT_FOUND)
```

### Sensitive Data Protection

#### Sensitive-Data encryption
__What / why ?__  <br>
Sensitive data such as passwords should never be stored in "clear" in a database. In case the database gets compromised (unwanted access by malicious people, leak, ...) anyone in possession of it could access all user accounts! Even worse, if the user has used the same password on other services (Facebook, Paypal, ...) these would also be compromised! 

Therefore, all sensitive data should be encrypted with a strong hash function! 

__Implementation__ <br>
To encrypt our sensitive data we used [bcrypt](https://www.npmjs.com/package/bcryptjs) which is an up-to-date hashing library that provides a simple way to include `salt` in the encryption. ([what is `salt`?](https://stackoverflow.com/questions/25586073/bcrypt-what-is-meant-salt-and-cost))

Upon creation of a user we immediately encrypt the received password before putting it into the database :
```py
...
data['password']= bcrypt.hashpw(data['password'].encode('utf8'), bcrypt.gensalt())
...
```

When the user signs in we check the "clear" password received with the stored hash :
```py
...
email = request.query_params.get('email')
pwd = request.query_params.get('pwd')
queryset = Persons.objects.filter(email=email)
if queryset:
    user = queryset.get()
    if bcrypt.checkpw(pwd.encode('utf8'), user.password.encode('utf8')):
        user.token = self.create_token(user)
...
```

#### HTTPS & Script-Transport-Policy
__What / why ?__ <br>
A website accessible with HTTP is a vulnerable website since everything that is sent to and from the server is sent in clear! We therefore only permit HTTPS connections and force-redirect HTTP connections to HTTPS. 

__Implementation__ <br>
To implement this we used the default `Django SecurityMiddleware` which provides the following options : 
```py
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https') #Authorize only HTTPS
SECURE_SSL_REDIRECT = True  #Redirect HTTP connections to HTTPS
SECURE_HSTS_SECONDS = 2592000    #STP -> 30days time period where website is not accessible over http conn. 
```
To prevent any connection over HTTP we added `Script-Transport-Policy` (STP) that informs the client's browser to only visit our website using HTTPS for a period of 30 days. 

> Note : the ssl certificate is delivered with Heroku (our deployment service)

### Referrer-Policy
__What / why ?__  <br>
" Referrer-Policy is a security header that can (and should) be included on communication from your website’s server to a client. The Referrer-Policy tells the web-browser how to handle referrer information that is sent to websites when a user clicks a link that leads to another page or website. "
(source: [Black Hills Information Security](https://www.blackhillsinfosec.com/fix-missing-referrer-policy-website/))

__Implementation__ <br>
Since we don't have any links to another website in our website we simply don't provide a `Referrer-Policy` header for our website. To implement this in Django we had to use an specific Django module named `django_referrer_policy.middleware.ReferrerPolicyMiddleware`. This allows us to set the referrer policy as follows :  
```py
REFERRER_POLICY = 'no-referrer' 
```

### Feature-Policy 
__What / why ?__ <br>
" The HTTP Feature-Policy header provides a mechanism to allow and deny the use of browser features in its own frame, and in content within any iframe elements in the document. " (source: [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Feature-Policy))

__Implementation__<br>
In our case the only element that wants to have access to a special feature is the map. At this stage of the developement we don't need it to have access to the position of the client so we disabled the `geolocation` directive :
```py
FEATURE_POLICY = {
    'geolocation': 'none',
}
```

### Content-Security-Policy (CSP)
__What / why ?__ <br>
" The HTTP Content-Security-Policy response header allows web site administrators to control resources the user agent is allowed to load for a given page. With a few exceptions, policies mostly involve specifying server origins and script endpoints. This helps guard against cross-site scripting attacks (XSS). " (source: [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy))

__Implementation__ <br>
To implement CSP we started by setting the default csp rule to `none` which prohibits everything. We then browsed our website and looked at the console's output for any SCP errors. We took note of every error and updated our csp settings accordingly to allow each of the banned contents. 

We finally ended up with the following configuration : 
```py
CSP_DEFAULT_SRC = ("'none'")  
CSP_CONNECT_SRC = ("'self'",'109.128.245.26:5432')  # ! change this IP with the ip address or url of your database 
CSP_STYLE_SRC = ("'self'","'unsafe-inline'",'fonts.googleapis.com','maxcdn.bootstrapcdn.com')
CSP_SCRIPT_SRC = ("'self'","'unsafe-inline'",'maps.googleapis.com')
CSP_FONT_SRC = ("'self'","'unsafe-inline'",'fonts.gstatic.com')
CSP_IMG_SRC = ("'self'","'unsafe-inline'",'data:','blob:','maps.googleapis.com','maps.gstatic.com')
CSP_MANIFEST_SRC = ("'self'","'unsafe-inline'",'toolbox-app.herokuapp.com')
```

### X-Frame-Options & X-Content-Type-Options
__What / why ?__ 
 - X-Frame-Options 
    " The X-Frame-Options HTTP response header can be used to indicate whether or not a browser should be allowed to render a page in a frame, iframe, embed or object. Sites can use this to avoid clickjacking attacks, by ensuring that their content is not embedded into other sites. " (source: [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options))
  <br>

 - X-Content-Type-Policy
    " The X-Content-Type-Options response HTTP header is a marker used by the server to indicate that the MIME types advertised in the Content-Type headers should not be changed and be followed. This is a way to opt out of MIME type sniffing, or, in other words, to say that the MIME types are deliberately configured. " (source: [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options)) 
    <br>

__Implementation__ <br>
We didn't configure anything, the default configuration is sufficient. 