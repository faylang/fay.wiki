See full history at: <https://github.com/faylang/fay/commits>

## 0.15.0.0 (Upcoming)
 * Expression level FFI calls, (ffi "alert('hello!')" :: Fay ())
 * Support pattern matches in let.
 * Smaller output for serialization code
 * --base-path flag to use a custom base (mainly for fay-prim)
 * Support existential quantification
 * Verify that GADTs using non-record syntax works

Bugfixes:
 * Fix a bug when an imported module contains types
 * Fix a bug with EModuleContents exports
 * Fix where clause inside pattern guards in function definitions


## 0.14.5.0 (2013-04-24)
* Support for newtypes (with no runtime cost!)
* --base-path flag to specify custom locations for fay-base
* Fix a bug where imports shadowing local bindings would prevent the local binding from being exported

## 0.14.4.0 (2013-04-21)
* Fix record updates on IE <= 8
* Import tweaks, will make compilation a lot faster (4x reported) when there are a lot of imports
* Parse hs sources with base fixities
