#### XML Parsing

```
- (void)parseXMLFileAtData:(NSData *)webData 
{
	NSXMLParser* dataParser = [[NSXMLParser alloc] initWithData:webData];
	[dataParser setDelegate:self];
 	[dataParser setShouldProcessNamespaces:NO];
	[dataParser setShouldReportNamespacePrefixes:NO];
	[dataParser setShouldResolveExternalEntities:NO];
	[dataParser parse];
}
```

#### Good references on NSURLProtocol
1)[NSURLProtocol](http://nshipster.com/nsurlprotocol/)

2)[Using NSURLProtocol for Injecting Test Data](http://www.infinite-loop.dk/blog/2011/09/using-nsurlprotocol-for-injecting-test-data/)

3)[NSURLProtocol Tutorial](http://www.raywenderlich.com/59982/nsurlprotocol-tutorial)

4)[iOS WebView remote html with local image files](http://stackoverflow.com/questions/5572258/ios-webview-remote-html-with-local-image-files)

5)[square/objc-mocktail on GitHub](https://github.com/square/objc-mocktail)

6)[kif-framework/AMYServer on GibHub](https://github.com/kif-framework/AMYServer)