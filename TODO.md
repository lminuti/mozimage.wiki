# Introduction

The main topic of the 2.0 release is the compliance of the Firefox extensions standards to be able to deploy to mozilla.org.

# V2.0

- Put every function, object and variable inside a namespace
- JsLib should be put inside a namespace (mozimage.jslib)
- Remove any hidden file or folder from the xpi
- Remove any _iframe_ or _browser_ without the _type_ attribute
- Remove 'string' inside _setTimeout_
- All code must work with the latest version of Firefox

# V2.1

- Add the mozimage_edit module
