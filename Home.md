# What's new
### 3.0.0
- Added new `Endpoint`s.
- Moved everything requiring encryption to **SwiftagramCrypto**.
- Conformed to [**ComposableRequest**](https://github.com/sbertix/ComposableRequest) `4.0`.

### 2.0.0
- Added new `Endpoint`s requiring encoding.
- Conformed to [**ComposableRequest**](https://github.com/sbertix/ComposableRequest) `3.0`.

### 1.2.1
- Added new `Endpoint`s related to user interaction.

### 1.2.0
- Changed `Package.swift` dependencies `Version` to only consider minors and patches.  
- Conformed to [**ComposableRequest**](https://github.com/sbertix/ComposableRequest) `2.0`.

### 1.1.0
- All the client logics and mechanics are now implemented by a separate library called [**ComposableRequest**](https://github.com/sbertix/ComposableRequest).
- `Paginated` tasks now have a completion block (`onComplete`).
- `Paginated` **Combine** `Publisher`s allow for pagination (and `publishOnce()` has been removed: call `publish().first()` instead), and custom `Requester`s.
- New [documentation](https://sbertix.github.io/Swiftagram).
