### Notes

#### Android

In Android, if it is Nougat or above, you can use the ```network-security-config.xml```, see [Network Security Configuration](https://developer.android.com/training/articles/security-config.html#CertificatePinning), or the following snippet: 

```
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config>
        <domain includeSubdomains="false">prodDomain.com</domain>
        <pin-set expiration="yyyy-mm-dd">
            <pin digest="SHA-256">[SHA pin]</pin>
        </pin-set>
    </domain-config>
    <domain-config>
        <domain includeSubdomains="false">qaDomain.com</domain>
        <pin-set expiration="yyyy-mm-dd">
            <pin digest="SHA-256">[SHA pin]</pin>
        </pin-set>
    </domain-config>
</network-security-config>
```

And for older version that uses OkHttp, it can use its CertificatePinner like the following - 

```
CertificatePinner certPinner = new CertificatePinner.Builder()
        .add("appmattus.com",
              "sha256/4hw5tz+scE+TW+mlai5YipDfFWn1dqvfLG+nU7tq1V8=")
        .build();

OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .certificatePinner(certPinner)
        .build();
```

To get a pin, use the following command -

```
openssl x509 -in [myPinnedCertificate.cer]  -inform der -pubkey -noout | openssl rsa -pubin -outform der | openssl dgst -sha256 -binary | openssl enc -base64
```

#### iOS

See this github project for pinning multiple certificates - [SSL pinning in Swift](https://github.com/Adis/swift-ssl-pin-examples). 

#### Cert Pinning and App Release Strategy

Release a new app with new cert and existing cert, release it to app store, and then after sometime once everyone install new app, release another version to remove the old one, see [SSL Pinning and certificate expiry](https://stackoverflow.com/questions/34567550/ssl-pinning-and-certificate-expiry). 

### References 

* [SSL pinning in iOS - Swift edition](https://infinum.co/the-capsized-eight/ssl-pinning-revisited)
* [Android Security: SSL Pinning](https://medium.com/@appmattus/android-security-ssl-pinning-1db8acb6621e)