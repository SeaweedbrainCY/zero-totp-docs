# Zero-TOTP docs
[docs.zero-totp.com](https://docs.zero-totp.com) The official docs of Zero-TOTP.


## Documented projects
- **[Zero-TOTP](https://zero-totp.com)** ([github](https://github.com/SeaweedbrainCY/zero-totp))
- **[Rescue Zero-TOTP](https://rescue.zero-totp.com)** ([github](https://github.com/SeaweedbrainCY/zero-totp-rescue))

## Contributions
Contributions on this docs are very welcome. A PR must be open before any addition or modification.

## Upgrading Hugo and Hextra
```sh
# Hextra (a Hugo module, pinned in zero-totp-docs/go.mod)
cd zero-totp-docs
hugo mod get -u github.com/imfing/hextra
hugo mod tidy

# Check the site still builds and looks right
cd .. && make serve
```
The Docker build uses `hugomods/hugo:debian` without a version, so it always pulls the latest Hugo and uses the Hextra version pinned in `go.mod`.

## Licenses 
Zero-TOTP's code and its docs are licensed under MIT license. 

This documentation is Powered by [Hextra](https://github.com/imfing/hextra) and [Hugo](https://gohugo.io/). Generously hosted by [GitHub](https://github.com/).
