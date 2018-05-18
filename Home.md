Welcome to the shikimori wiki!

TODO
- ~~make 'treat warnings as errors' for building on travis~~
- ~~configure 'app name' from plist (new app creation == create Auth.plist)~~
- ~~rename: urlBuilder -> URLFactory, requestBuilder -> RequestFactory~~
- ~~swift 4 enum style: .Fetch -> .fetch~~
- Mapper.decode() is inconcistency -> Mapper.map() or Decoder.decode()
- Mapper is bound to Http, but it shouldnt depend on transfer protocol; should it depend on json?
- jaon decoder is taken from Sal, seems that this dependency is incorrect
