## test h1
## Something that you should know

WcfExt provides another way to do Dependency Injection on WCF Service beside using InstanceProvider as described at http://msdn.microsoft.com/en-us/library/vstudio/hh323725(v=vs.100).aspx

I tried the InstanceProvider and discovered that when we use Single InstanceContextMode 

    ... 
    [ServiceBehavior(InstanceContextMode = InstanceContextMode.Single)]
    public class Service1 : IService1
    {
    ...

InstanceProvider didn't work, I got NullReferenceException everywhere. Why ? After hours of investigation, I found out that in Single mode, the ServiceHost creates a singleton service instance and hide that instance at the very beginning when ServiceHostFactory creates the ServiceHost. It didn't use the InstanceProvider and therefore none of the dependencies resolved. Also, there's no way I could do to interfere that process, the ServiceHost named that instance as "hiddenSingleton".

Because of that I chose a different point to do the DI, it is at **InstanceContextInitializer**. At InstanceContextInitializer I registered an event handler to **InstanceContext.Opened** event. In that handler, I obtained the Service Instance by **InstanceContext.GetServiceInstance()** method and called the DependencyResolver for injecting service's dependencies. Here is the implementation of **WcfExt.DependencyInjection.DiInstanceContextInitializer** class:

    public class DiInstanceContextInitializer : IInstanceContextInitializer
    {
        /// <summary>
        /// Dependency resolver
        /// </summary>
        public IDependencyResolver Resolver { get; private set; }

        public DiInstanceContextInitializer(IDependencyResolver resolver)
        {
            Resolver = resolver;
        }

        /// <summary>
        /// Initialize InstanceContext
        /// </summary>
        /// <param name="instanceContext"></param>
        /// <param name="message"></param>
        public void Initialize(InstanceContext instanceContext, Message message)
        {
            // Ensure handler's removal
            instanceContext.Opened -= InstanceContextOpendedHandler;

            // Add event handler for Opened event
            instanceContext.Opened += InstanceContextOpendedHandler;
        }

        /// <summary>
        /// Handler for injecting dependencies when Service instance is ready to be used
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void InstanceContextOpendedHandler(object sender, EventArgs e)
        {
            if (!(sender is InstanceContext)) return;

            // Inject dependencies on service instance
            var context = sender as InstanceContext;
            var serviceInstance = context.GetServiceInstance();
            Resolver.Inject(serviceInstance);
        }
    }

Why Opened event ? Because it fired error and said that Service Instance can only be used after opened when I try to call GetServiceInstance during initialization. Anyway, it worked well with Single mode.

## How to apply Dependency Injection on WCF Service

#### Create a Dependency Resolver

You need a Dependency resolver by implement **WcfExt.DependencyInjection.IDependencyResolver** interface. Below is an example of implementing that interface with Ninject

    using System;
    using System.Linq;
    using Ninject;
    using Ninject.Parameters;
    using WcfExt.DependencyInjection;

    namespace WcfService1.Infrastructure
    {
        public class NinjectDependencyResolver : IDependencyResolver
        {
            private static readonly IKernel _kernel = new StandardKernel();

            public static IKernel Kernel
            {
                get { return _kernel; }
            }

            public T CreateInstance<T>(object constructorParams = null)
            {
                return (T) CreateInstance(typeof (T), constructorParams);
            }

            public object CreateInstance(Type type, object constructorParams = null)
            {
                var parameters = constructorParams != null ?
                    GetParameters(constructorParams) : null;
                return Kernel.Get(type, parameters); 
            }

            public void Inject(object target)
            {
                Kernel.Inject(target);
            }

            private static IParameter[] GetParameters(object input)
            {
                var fields = input.GetType().GetFields();
                return fields.Select(field => new ConstructorArgument(field.Name, field.GetValue(input)))
                             .Cast<IParameter>()
                             .ToArray();
            }
        }
    }

#### Create a DependencyResolver Factory

Dependency Resolver factory provides the Dependency resolver instance to the InstanceContextInitializer. The benefits of the factory pattern here is that you will have a chance to customize the creation of resolver and you can keep a single instance of resolver if you want. The Dependency Resolver factory should implement **WcfExt.DependencyInjection.IDependencyResolverFactory** interface.

Below is example of NinjectResolverFactory, in this example I keep only 1 singleton of NinjectDependencyResolver.

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Web;
    using WcfExt.DependencyInjection;

    namespace WcfService1.Infrastructure
    {
        public class NinjectResolverFactory : IDependencyResolverFactory
        {
            private static readonly NinjectDependencyResolver _singleton = new NinjectDependencyResolver();

            static NinjectResolverFactory()
            {
                NinjectDependencyResolver.Kernel
                                         .Bind<IStringProvider>()
                                         .To<StringProvider>();
            }

            public IDependencyResolver CreateResolver()
            {
                return _singleton;
            }
        }

        
    }

The above factory also binds the IStringProvider interface to StringProvider class. Here is the implementation of StringProvider

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Web;

    namespace WcfService1
    {
        public interface IStringProvider
        {
            string Hello();
        }

        public class StringProvider : IStringProvider
        {
            public string Hello()
            {
                return "Hello";
            }
        }
    }

#### Apply dependency injection configuration

Go to app.config or web.config file and apply the following configuration

    ...
    <system.serviceModel>
      <extensions>
        <behaviorExtensions>
          <add name="dependencyInjection" type="WcfExt.Configuration.DiServiceBehaviorExtensionElement,WcfExt" />
          <add name="customAuthentication" type="WcfExt.Configuration.CustomServiceAuthenticationExtensionElement,WcfExt" />
        </behaviorExtensions>
      </extensions>
      <behaviors>
        ...
        <serviceBehaviors>
          <behavior>
            ...
            <dependencyInjection resolverFactoryType="WcfService1.Infrastructure.NinjectResolverFactory, WcfService1"/>
            ...
          </behavior>
        </serviceBehaviors>
      </behaviors>
      ...
    </system.serviceModel>
    ...

#### Now try it

I created a Service class as below

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Net;
    using System.Runtime.Serialization;
    using System.ServiceModel;
    using System.ServiceModel.Web;
    using System.Text;
    using Ninject;

    namespace WcfService1
    {
        [ServiceBehavior(InstanceContextMode = InstanceContextMode.Single)]
        public class Service1 : IService1
        {
            [Inject]        
            public IStringProvider StringProvider { get; set; }
        
            public string GetData()
            {
                return StringProvider.Hello();
            }
        }
    }

The StringProvider now is injected by the NinjectDependencyResolver.