WcfExt provides a Custom Authentication mechanism which allows developers developing their own method of WCF security. It supports .NET 4.0 and 4.5.

## Install WcfExt

Open Visual Studio's Package Management Console and execute the flowing command:

    Install-Package WcfExt


## Configuration changes after installation

Checking project's application config file (web.config or app.config), you will see that there is a new Behavior extension registered as following:

    <configuration>
      ...
      <system.serviceModel>
        ...
        <extensions>
          <behaviorExtensions>
            ...
            <add name="customAuthentication" type="WcfExt.Configuration.CustomServiceAuthenticationExtensionElement,WcfExt" />
          </behaviorExtensions>
        </extensions>    
      </system.serviceModel>
    </configuration>


## Mechanism

WcfExt provides the following classes and interfaces
 - **CustomAuthorizationManager** class 
 - **IUserCredentialIssuer** interface
 - **UserCredential** class
 - **CustomServiceAuthenticationBehavior** class

**CustomAuthorizationManager** is the heart of of the service authentication. It intercepts the early phase of a WCF service request and then invokes the **IUserCredentialIssuer** to get the client's credential, the returned value of the credential issuer is an **UserCredential** object. Depending on the Custom Authentication configurations, it will validate retrieved UserCredential against a **UserNamePasswordValidator** or a **MembershipProvider**. 

**IUserCredentialIssuer** interface allows developer implementing a credential issuer in order to integrate with CustomAuthorizationManager. The issuer reads the incoming message for extracting the client's credential, the credential include a pair of UserName and Password, after that it returns an UserCredential object to CustomAuthorizationManager. **WcfExt.Authentication.BasicWebHttpCredentialIssuer** is an concrete implementation of this interface for reading the Authorization header from HTTP message.

**UserCredential** is just an Data object with 2 properties Username and Password

**CustomServiceAuthenticationBehavior** is used for configure the Custom Authentication.



**_Note_** : You may wonder why it has the name CustomAuthorizationManager but not the CustomAuthenticationManager. We have 2 config elements in service behavior config **<seviceAuthenticationManager>** and **<serviceAuthorization>**. In the beginning, I used the ServiceAuthenticationManager, when authentication failed I tried to throw a WebFaultException with 401 but the client received 400, I don't know the reason, researching a way to solve this, then maybe in later release it will be CustomAuthenticationManager. And I move the whole thing to Service Authorization, it may not the right place to put the authentication but it solved my problem at the moment.

## Using Custom Authentication

#### You need a Credential Issuer

Create your own class that implements IUserCredentialIssuer. You can have a look at **WcfExt.Authentication.BasicWebHttpCredentialIssuer** to see how I implemented it. The ultimate goal of Credential is just reading the incomming Message and return Username/Password back to the CustomAuthorizationManager.

#### Using UserNamePassword validator

You can use an UserNamePassword validator for checking client credential. Create your own UserNamePassword validator by inheriting **System.IdentityModel.Selectors.UserNamePasswordValidator** class. Here is the implement of my FriendServiceValidator class in a project that I'm working on

    using System;
    using System.Collections.Generic;
    using System.IdentityModel.Selectors;
    using System.Linq;
    using System.Security.Authentication;
    using System.Web;
    using Ninject;
    using RestService.Infrastructure.DI;
    using RestService.Infrastructure.Model;
    using RestService.Infrastructure.Model.Repositories;

    namespace RestService.Infrastructure.Authentication
    {
        public class FriendServiceValidator : UserNamePasswordValidator
        {
            [Inject]
            public IUserRepository UserRepository { get; set; }

            public FriendServiceValidator()
            {
                var resolver = new ServiceNinjectResolverFactory().CreateResolver();
                resolver.Inject(this);
            }

            public override void Validate(string userName, string password)
            {
                using (DataContext.Create<FriendDbContext>())
                {
                    var user = UserRepository.FindByLoginName(userName);
                    if (user == null ||
                        (user.SessionToken.ToString().ToLower() != password.ToLower()) ||
                        user.SessionExpired < DateTime.Now)
                    {
                        if (user != null)
                        {
                            user.SessionToken = Guid.Empty;
                            DataContext.SaveAllChanges();
                        }
                        throw new AuthenticationException();
                    }
                    user.SessionExpired = DateTime.Now.AddDays(1);
                    DataContext.SaveAllChanges();
                }
            }
        }
    }

You should raise an exception when authentication fail.

Next, configure the application config file as following

    <system.serviceModel>
      ...
      <behaviors>
        ...
        <serviceBehaviors>
          <behavior>
            <serviceAuthorization serviceAuthorizationManagerType="WcfExt.Authentication.CustomAuthorizationManager, WcfExt" />
            <customAuthentication provider="Validator" userCredentialIssuerType="Your.Custom.Credential.Issuer,YourAssembly" usernamePasswordValidatorType="RestService.Infrastructure.Authentication.FriendServiceValidator, RestService" />
            ...
          </behavior>
        ...
        </behaviors/
        ...
    <system.serviceModel>      

#### Using MembershipProvider

You may working on an ASP.NET application and using a MembershipProvider for your application, you can configure your config file as follwing:

    <system.serviceModel>
      ...
      <behaviors>
        ...
        <serviceBehaviors>
          <behavior>
            <serviceAuthorization serviceAuthorizationManagerType="WcfExt.Authentication.CustomAuthorizationManager, WcfExt" />
            <customAuthentication provider="Membership" userCredentialIssuerType="Your.Custom.Credential.Issuer,YourAssembly" membershipProviderName="YourMemebershipProviderName" />
            ...
          </behavior>
        ...
        </behaviors/
        ...
    <system.serviceModel>

#### That's it

I have implement BasicWebHttpAthorizationManager which allows me using Basic Authentication on my REST services. Check it [here](https://github.com/khoanguyen/WcfEx/wiki/Basic-Authentication-for-REST-service---WebHttpBinding)