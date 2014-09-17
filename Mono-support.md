![](http://upload.wikimedia.org/wikipedia/en/thumb/b/b4/Mono_project_logo.svg/100px-Mono_project_logo.svg.png)

`WebSocketListener` works well with Mono, but it needs a small aid. Because it uses the [TPL Dataflow library](http://msdn.microsoft.com/en-us/library/hh228603(v=vs.110).aspx), it requires the `System.Diagnostics.Tracing` assembly that is not shipped by default in all Mono installations.

There is an [example of a working MonoDevelop solution with WebSocketListener](//github.com/vtortola/WebSocketListener/tree/master/samples/MonoEchoServer) in the [samples](//github.com/vtortola/WebSocketListener/wiki/WebSocketListener-Samples).

To make `WebSocketListener` work in your MonoDevelop solution you will need the `System.Diagnostics.Tracing` assembly:

 1-. Download the [Portable Library Reference Assemblies] (http://www.microsoft.com/en-gb/download/details.aspx?id=40727) on a Windows machine and install it.

 2-. Find the installation folder, and copy `PortableReferenceAssemblies\v4.5\Profile\Profile7\System.Diagnostics.Tracing.dll` to your project.

 3-. Add it as reference to your project.

 4-. Ensure you have [NuGet for MonoDevelop](//github.com/mrward/monodevelop-nuget-addin).

 5-. Use it to install [WebSocketListener](//www.nuget.org/packages/vtortola.WebSocketListener/).

![](https://raw.githubusercontent.com/vtortola/WebSocketListener/master/samples/MonoEchoServer/nuGet.png)

 6-. By installing `WebSocketListener`, NuGet will install TPL Dataflow as dependency:

![](https://raw.githubusercontent.com/vtortola/WebSocketListener/master/samples/MonoEchoServer/nuGet2.png)
 
 7-. It should work now.

![](https://raw.githubusercontent.com/vtortola/WebSocketListener/master/samples/MonoEchoServer/running.png)

Thanks to [Matt Ward for the trick](http://stackoverflow.com/a/23591322/307976). 