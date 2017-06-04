### Simple Test

```
public async Task Test()
{
	AspNetTestServer.IsDefaultAppDomain = true;
	
	AspNetTestServer.Start<Global>(new StartApplicationArgs
	{
		PhysicalDirectory = @"C:\MySolutionFolder\MyWebProjFolder"
	});

	using (var client = AspNetTestServer.GetHttpClient<Global>())
	using (var response = await client.GetAsync("/SomeRoute").ConfigureAwait(false))
	{
		response.EnsureSuccessStatusCode();
	}
	
	await AspNetTestServer.Stop<Global>().ConfigureAwait(false);
}
```

Typically you will be running ANTS from a test method in a test project. Generally, tests in a test project do not run in the default App Domain. So when starting your test, you need to set `AspNetTestServer.IsDefaultAppDomain` to true. This will tell ANTS that the current App Domain should be treated as the default App Domain.

When you want to start an Asp.Net application you need to call the `AspNetTestServer.Start` method. In the example above, `Global` is the class that inherits from [HttpAplication](https://msdn.microsoft.com/en-us/library/system.web.httpapplication(v=vs.110).aspx) and is used to start the Asp.Net application (this is usually defined in the Global.asax file in the web project).

It is required that you provide the `PhysicalDirectory` value. This is the same directory where the code and project files are for the web project. The `AspNetTestServer.GetHttpClient` method is used to create an [HttpClient](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx) that can be used to send http requests to the Asp.Net application.

Make sure to call the `AspNetTestServer.Stop` method to stop the Asp.Net application. Not calling this method could cause unexpected problems. This is because running multiple tests means that all those tests execute in the same process and generally in the same App Domain. This means when one test starts the Asp.Net application and does not stop it, then the next test will still show the Asp.Net application as already running.

### Test With Configurations

When testing an Asp.Net application you may want to load test connection strings, configuration settings, or even mocked dependencies into the Asp.Net application to make it more test friendly. ANTS supports this by allowing you to bootstrap a domain worker to the App Domain the Asp.Net application runs in. A domain worker is an instance of a class inherited from the [AppDomainWorker](https://github.com/CyAScott/Ants/blob/master/src/Ants/AppDomainWorker.cs) class that exists in the same App Domain as the Asp.Net application. It has methods that can be overridden and are execute before and after the Asp.Net application starts. A working example of a test with a domain worker can be found [here](https://github.com/CyAScott/Ants/blob/master/src/Ants.Tests/ExampleTest.cs) and [here](https://github.com/CyAScott/Ants/blob/master/src/Ants.Tests/TestBootstrap.cs). Here is a simpler example:

```
public class MyAppDomainWorker : AppDomainWorker
{
	public override void AfterApplicationStarts()
	{
		//here you can run code after the ASP.NET application starts
	}

	public override void BeforeApplicationStarts()
	{
		//here is where you can set config settings for the test (i.e. connection strings, etc.)	}
	}
}

[Test]
public async Task Test()
{
	AspNetTestServer.IsDefaultAppDomain = true;

	AspNetTestServer.Start<Global>(new StartApplicationArgs<MyAppDomainWorker>
	{
		PhysicalDirectory = @"C:\MySolutionFolder\MyWebProjFolder"
	});

	using (var client = AspNetTestServer.GetHttpClient<Global>())
	{
		//here we can make rest calls to the ASP.NET application
	}

	await AspNetTestServer.Stop<Global>().ConfigureAwait(false);
}
```

In the example above, when ANTS starts the Asp.Net application it creates an instance `MyAppDomainWorker` in the same App Domain the Asp.Net application runs in. You can use `AfterApplicationStarts` and `BeforeApplicationStarts` methods to help load you test configurations.

### Test With Configurations and Callbacks to the Default App Domain

Sometimes your domain worker for the Asp.Net application will need to communicate with the default App Domain were the test is running. ANTS supports this by creating a domain worker for the default App Domain. This domain worker is a singleton (created once for the process). Below is a modified example from the example above:

```
public class MyDefaultAppDomainWorker : MarshalByRefObject
{
	public void ApplicationStarted(MyAppDomainWorker worker)
	{
		//this code executes on the default app domain
	}
}

public class MyAppDomainWorker : AppDomainWorker<MyDefaultAppDomainWorker>
{
	public override void AfterApplicationStarts()
	{
		//here you can run code after the ASP.NET application starts

		//here is a proxy call to the default app domain to process work on the default domain
		DefaultAppDomainWorker.ApplicationStarted(this);
	}

	public override void BeforeApplicationStarts()
	{
		//here is where you can set config settings for the test (i.e. connection strings, etc.)
	}
}

[Test]
public async Task Test()
{
	AspNetTestServer.IsDefaultAppDomain = true;

	AspNetTestServer.Start<Global>(new StartApplicationArgs<MyAppDomainWorker>
	{
		PhysicalDirectory = TestHelper.WebProjectDirectory
	});

	using (var client = AspNetTestServer.GetHttpClient<Global>())
	{
		//here we can make rest calls to the ASP.NET application
	}

	await AspNetTestServer.Stop<Global>().ConfigureAwait(false);
}
```
