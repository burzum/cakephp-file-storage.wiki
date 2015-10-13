# Roadmap

Here is the rough plan for the next few upcoming releases:

## 1.0

Doing a **1.0.0** (without the RC) release to allow people to stay on ~1.0. 1.0 will be immediately followed by the 1.1.0 release.

## 1.1.0

* Merging the event overhaul and doing a **1.1.0-RC** release. People can upgrade by switching to ~3.1. Waiting for feedback.
* Releasing **1.1.0** when the RC feedback was OK.

## 1.2.0

* Switch the StorageManager inplementation to a [separate repository](https://github.com/burzum/storage-factory) that will feature the Flysystem lib besides Gaufrette as well so that people can pick the one underlying storage lib they like. This refers to [#56](https://github.com/burzum/cakephp-file-storage/issues/56)

## 2.0.0

**Backward compatibility breaking release!**

Far future, probably in ~12 month as of today 2015-08-05, **will** drop the old listeners and other legacy code but **should** provide as much BC as possible through the new listeners. But expect BC breaking changes!

- [ ] Change `record` in the event options to`entity` to match Cake3s naming 
- [ ] Remove the old listeners /src/Event/
- [ ] Remove the lib folder /src/Lib/
- [ ] Simplify the ImageHelper to reflect the changes from the 1.1.0 branch but keep it because of the fallback functionality
- [ ] Remove the deprecated event `FileStorage.ImageHelper.imagePath`, it has already been replaced by `ImageVersion.getVersions`
- [ ] *Might* use the silly PSR-2 aka "spaces!!!!" standard

# Previous Releases

## 0.x

Old CakePHP 2.x version of the plugin.