### Creating an Share Extension

* [Building a Simple Share Extension in iOS 8 App - ImageUploader](https://www.appcoda.com/ios8-share-extension-swift/)
* [How-to Build an iOS Share Extension in Swift - Post URL](https://hackernoon.com/how-to-build-an-ios-share-extension-in-swift-4a2019935b2e)
* [Building Action Extensions in iOS 8 - Bookmarker](https://www.appcoda.com/ios-8-action-extensions-tutorial/)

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

### Other References
* [Fastlane Primer: Set up Ruby Envirments for Fastlane and Cocoapods](https://allforios.wordpress.com/2018/08/06/fastlane-primer/)
* [Adding settings to your iOS app](https://medium.com/@abhimuralidharan/adding-settings-to-your-ios-app-cecef8c5497) How to add app settings to your app and monitor and handle value changes. 
* [REST Client in Swift with Promises](https://oramind.com/rest-client-in-swift-with-promises/) Love that in this article how to construct a response structure containing both error response body(APIError) and normal response body(APIResponse) using Swift Generic. It uses ObjectMapper and PromiseKit as a great design pattern; wish to have more clarification/details over how AlamoFire is used.  
* [How to write Networking Layer in Swift (2nd version)](http://danielemargutti.com/2017/09/10/how-to-write-networking-layer-in-swift-2nd-version/#schema_based_environment) A full blown version of networking layer implementation. It may be overblown with too many abstractions, though giving a good idea on how we can abstract each entities in a networking context for iOS application. 
* [TestFlight Tutorial: iOS Beta Testing](https://www.raywenderlich.com/5352-testflight-tutorial-ios-beta-testing)
* [App Store Connect Help - Beta Testing with TestFlight](https://help.apple.com/app-store-connect/#/devdc42b26b8)