`WebSocketListener` works well with Mono, but it needs a little adjustment. Because it uses the [TPL Dataflow library](http://msdn.microsoft.com/en-us/library/hh228603(v=vs.110).aspx), it requires the `System.Diagnostics.Tracing` assembly that is not shipped by default in all Mono installations.

To make `WebSocketListener` work in your MonoDevelop solution you will need the `System.Diagnostics.Tracing` assembly:

 1. Download the [Portable Library Reference Assemblies] (http://www.microsoft.com/en-gb/download/details.aspx?id=40727) on a Windows machine and install it.
 2. Find the installation folder, and copy `PortableReferenceAssemblies\v4.5\Profile\Profile7\System.Diagnostics.Tracing.dll` to your project.
 3. Add it as reference to your project.
 4. Ensure you have [NuGet for MonoDevelop](https://github.com/mrward/monodevelop-nuget-addin).
 5. Use it to install [TPL Dataflow](https://www.nuget.org/packages/Microsoft.Tpl.Dataflow/).
 6. It should work now.

Thanks to [Matt Ward for the trick](http://stackoverflow.com/a/23591322/307976). 