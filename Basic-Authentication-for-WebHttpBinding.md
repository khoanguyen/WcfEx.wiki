Derived from CustomAuthorizationManager, **WcfExt.Authentication.BasicWebHttpAuthorizationManager** class allows using Basic Authentication for authenticating client with REST service.

## Usage

There is already **BasicHttpCredentialIssuer **class which for using with **BasicWebHttpAuthorizationManager** you don't need a custom Credential issuer.

But you still need UserNamePassword validator or MembershipProvider. Check [Custom Authentication](https://github.com/khoanguyen/WcfEx/wiki/Custom-Authentication)

Configure your web.config or app.config file as following:

    <system.serviceModel>
      ...
      <behaviors>
        ...
        <serviceBehaviors>
          <behavior>
            <serviceAuthorization serviceAuthorizationManagerType="WcfExt.Authentication.BasicWebHttpAuthorizationManager, WcfExt" />
            <customAuthentication provider="Validator" usernamePasswordValidatorType="RestService.Infrastructure.Authentication.FriendServiceValidator, RestService" />
            ...
          </behavior>
        ...
        </behaviors/
        ...
    <system.serviceModel>

## Consuming the service

    // Create binding with Transport security and Basic Authentication
    var binding = new WebHttpBinding(WebHttpSecurityMode.TransportCredentialOnly);
    binding.Security.Transport.ClientCredentialType = HttpClientCredentialType.Basic;

    // Create WebChannelFactory
    var factory = new WebChannelFactory<IServiceContract>(binding,
        new Uri("http://server.address/Service.svc"));
            
    // Set client credential
    factory.Credentials.UserName.UserName = "username";
    factory.Credentials.UserName.Password = "password";

    // Create service proxy
    var proxy = factory.CreateChannel();

