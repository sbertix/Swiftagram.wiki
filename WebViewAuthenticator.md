# WebViewAuthenticator

<dl>
<dt><code>canImport(WebKit)</code></dt>
<dd>

A `class` describing an `Authenticator` relying on a `WKWebView` to fetch cookies.

``` swift
@available(iOS 11.0, macOS 10.13, *) public final class WebViewAuthenticator<Storage: Swiftagram.Storage>: Authenticator
```

## Usage

``` swift
class LoginViewController: UIViewController {
    /// The web view.
    var webView: WKWebView? {
        didSet {
            guard let webView = webView else { return }
            webView.frame = view.frame
            view.addSubview(webView)
        }
    }

    override func viewDidLoad() {
        super.viewDidLoad()

        // Authenticate.
        WebViewAuthenticator { self.webView = $0 }
            .authenticate {
                switch $0 {
                case .failure(let error): print(error.localizedDescription)
                case .success: print("Logged in")
                }
            }
    }
}
```

</dd>
</dl>

## Inheritance

[`Authenticator`](Authenticator)

## Initializers

## init(storage:webView:)

<dl>
<dt><code>canImport(WebKit)</code></dt>
<dd>

Init.

``` swift
public init(storage: Storage, webView: @escaping (WKWebView) -> Void)
```

### Parameters

  - storage: A concrete `Storage` value.
  - webView: A block outputing a configured `WKWebView`.

</dd>
</dl>

## Properties

## storage

<dl>
<dt><code>canImport(WebKit)</code></dt>
<dd>

A `Storage` instance used to store `Secret`s.

``` swift
var storage: Storage
```

</dd>
</dl>

## userAgent

<dl>
<dt><code>canImport(WebKit)</code></dt>
<dd>

Defaults to Safari on an iPhone with iOS 13.1.3.

``` swift
var userAgent: String = ["Mozilla/5.0 (iPhone; CPU iPhone OS 13_1_3 like Mac OS X)",
                                    "AppleWebKit/605.1.15 (KHTML, like Gecko)",
                                    "Version/13.0.1 Mobile/15E148 Safari/604.1"].joined()
```

</dd>
</dl>

## Methods

## authenticate(\_:)

<dl>
<dt><code>canImport(WebKit)</code></dt>
<dd>

Return a `Secret` and store it in `storage`.

``` swift
public func authenticate(_ onChange: @escaping (Result<Secret, Error>) -> Void)
```

  - parameter onChange: A block providing a `Secret`.

</dd>
</dl>

## userAgent(\_:)

<dl>
<dt><code>canImport(WebKit)</code></dt>
<dd>

Set `userAgent`.

``` swift
public func userAgent(_ userAgent: String?) -> WebViewAuthenticator<Storage>
```

  - parameter userAgent: A `String` representing a valid user agent.

</dd>
</dl>
