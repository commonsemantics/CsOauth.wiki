CsOAuth provides OAuth integration for the CommonSemantics backend to restrict resource access to only authenticated users accessing the system through a set of defined client systems.

As follows are the instructions for installing the CsOAuth plugin into the main project that utilises the CommonSemantics user backend.

It is dependent on both the CsUsers (for the users to authenticate) and CsSystems (for the client systems that can access the application) plugins so both of these must be present in the target project.
The following steps describe the files that need to be changed. In each case the entries that are to be modified can be found in the appropriate file in the source of CsOAuth (e.g. if we are editing BuildConfig.groovy the additional entries exist in the BuildConfig.groovy file checked into this project).

***
**BUILDING**
Edit the BuildConfig.groovy file and ensure the plugins section also includes the following plugins:

```
plugins {
	compile ":spring-security-core:2.0-RC2"
	compile ":spring-security-oauth2-provider:1.0.5.2"
}
```
Also edit the BuildConfig.groovy file ensuring that the following line links to the CsOAuth source project.
```
grails.plugin.location.'cs-oauth' = '../path/to/CsOauth'
```
***
Edit the Config.groovy file and modify the following existing entries in the file to include the following:
Note that any entries that are specified as _['permitAll']_ that should be protected need to be changed to have the _['ROLE_ADMIN', 'ROLE_MANAGER', 'ROLE_USER']_ permission.
```
// OAuth Security Protection (Also comment out pages that should no longer be public)
grails.plugin.springsecurity.controllerAnnotations.staticRules = [
	'/**'						: ['ROLE_ADMIN', 'ROLE_MANAGER', 'ROLE_USER'],
	'/oauth/authorize.dispatch'	: ['ROLE_ADMIN', 'ROLE_MANAGER', 'ROLE_USER'],
	'/oauth/token.dispatch'		: ['ROLE_CLIENT']
]

// For OAuth add to the existing Auth Providers
grails.plugin.springsecurity.providerNames = [
	"daoAuthenticationProvider",
	"customAuthenticationProvider",
	"clientCredentialsAuthenticationProvider"
]


// Enable client credentials grant type
grails.plugin.springsecurity.oauthProvider.defaultClientConfig.authorizedGrantTypes = ["authorization_code", "refresh_token", "client_credentials"]
grails.plugin.springsecurity.oauthProvider.defaultClientConfig.authorities = ["ROLE_CLIENT"]

// Enable HTTP Basic for the access token request URL
grails.plugin.springsecurity.useBasicAuth = true
grails.plugin.springsecurity.basic.realmName = "Annotopia"
grails.plugin.springsecurity.filterChain.chainMap = [
	'/oauth/token': 'JOINED_FILTERS,-exceptionTranslationFilter',
	'/**': 'JOINED_FILTERS,-basicAuthenticationFilter,-basicExceptionTranslationFilter'
]
```

***
Edit the resources.groovy file and modify the beans entry to include the following options:
```
import org.springframework.security.oauth2.provider.token.DefaultTokenServices;
import org.commonsemantics.grails.security.oauth.OAuthAuthorizationCodeTokenGranter;
import org.commonsemantics.grails.security.oauth.OAuthClientCredentialsAuthenticationProvider;
import org.commonsemantics.grails.security.oauth.OAuthClientDetailsService;
import org.commonsemantics.grails.security.oauth.OAuthTokenStore;
import org.springframework.security.oauth2.provider.CompositeTokenGranter;
import org.springframework.security.oauth2.provider.client.ClientCredentialsTokenGranter;
import org.springframework.security.oauth2.provider.code.InMemoryAuthorizationCodeServices;
import org.springframework.security.oauth2.provider.refresh.RefreshTokenGranter;

beans = {
	
	// OAuth
	customOAuthAuthenticationProvider(OAuthClientCredentialsAuthenticationProvider)

	clientDetailsService(OAuthClientDetailsService) {
		grailsApplication = ref("grailsApplication")
	}

	tokenStore(OAuthTokenStore)
	
	tokenServices(DefaultTokenServices) {
		tokenStore = ref("tokenStore")
		supportRefreshToken = "true"
		clientDetailsService = ref("clientDetailsService")
		accessTokenValiditySeconds = 86400
	}
	
	authorizationCodeServices(InMemoryAuthorizationCodeServices)
	
	oauth2TokenGranter1(OAuthAuthorizationCodeTokenGranter,
			tokenServices = ref("tokenServices"),
			authorizationCodeServices = ref("authorizationCodeServices"),
			clientDetailsService = ref("clientDetailsService"))
	 
	oauth2TokenGranter2(RefreshTokenGranter,
			tokenServices = ref("tokenServices"),
			clientDetailsService = ref("clientDetailsService"))

	oauth2TokenGranter3(ClientCredentialsTokenGranter,
			tokenServices = ref("tokenServices"),
			clientDetailsService = ref("clientDetailsService"))

    oauth2TokenGranter(CompositeTokenGranter, [ref("oauth2TokenGranter1"), ref("oauth2TokenGranter2"), ref("oauth2TokenGranter3")])
	
}
```

***
**TESTING**
Finally we can test if this is working after compiling the application.

Visit the following URL to prompt the user for authorisation to allow access to the protected backend.
Where _server_ is the server that is executing the application, _SystemShortName_ is the short name for a system that has already been created and _RedirectURI_ is the URI to redirect to with the intermediate code. For testing purposes the _RedirectURI_ can be specified as any URL that does not exist (e.g. _http://localhost:8070/_) as we are simply going to manually extract the code that is passed to this URL.
```
http://<server>/oauth/authorize?response_type=code&client_id=<SystemShortName>&redirect_uri=<RedirectURI>
```
After logging in and clicking the 'authorize' button the browser will redirect to the redirect URI and append `?code=XXXX` to the URL string, take this code and put it in the next request and submit using CURL.
Where _SystemSecretKey_ is the secret key for the system defined earlier and _Code_ is the code we received in the previous step. Note that the _RedirectURI_ must be exactly the same as the previous step as this is one of the validation steps to ensure the same client is requesting the token.
Note that we are setting the _SystemShortName_ and the _SystemSecretKey_ as HTTP Basic username and password respectively, the backend will not accept these values if passed as URL parameters.
```
curl -X POST -u <SystemShortName>:<SystemSecretKey> http://<server>/oauth/token?grant_type=authorization_code&code=<Code>&redirect_uri=<RedirectURI>
```
After submitting we will receieve some JSON, the first entry being our new access token. 
Store the values for the access token and refresh token, we will need these later.
We can test this with something similar to the following CURL command if we are using a protected web service.
Where _path_ is the resource we wish to access and _AccessToken_ is the token we received in the previous step.
```
curl -i -X GET http://<server>/<path> -H "Content-Type: application/json" -H "Authorization: Bearer <AccessToken>"
```

***
The last test is to generate a new access token using the refresh token we got after requesting the access token which is achieved by accessing the following URL.
Where _SystemShortName_ is the name and _SystemSecretKey_ is the secret key for the system defined earlier and _RefreshToken_ is the refresh token we received when we got the access token. Note that the _RedirectURI_ must be exactly the same as the previous step as this is one of the validation steps to ensure the same client is requesting the token.
```
http://<server>/oauth/token?grant_type=refresh_token&client_id=<SystemShortName>&client_secret=<SystemSecretKey>&refresh_token=<RefreshToken>&redirect_uri=<RedirectURI>
```