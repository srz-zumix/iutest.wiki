# Welcome to the iutest wiki!

## What is iutest



## for iutest developer

### How to create new release

1. Update version ([iutest_ver.hpp](https://github.com/srz-zumix/iutest/blob/master/include/iutest_ver.hpp), [Doxyfile](https://github.com/srz-zumix/iutest/blob/master/docs/Doxyfile), [iutest.nuspec](https://github.com/srz-zumix/iutest/blob/master/projects/nuget/iutest.nuspec))
1. Update CHANGELOG ([CHANGES.md](https://github.com/srz-zumix/iutest/blob/master/CHANGES.md))
1. Check ci status
   1. If there is a failure, correct it so that the test passes.
1. Create new tag, git tag -a vX.XX.X -m 'version X.XX.X'
1. Create github release
   1. Title: "version X.XX.X"
   1. Describe the release: copy from CHANGED.md
1. Create OSDN release
   1. package build status: [![Build status](https://ci.appveyor.com/api/projects/status/rhaed70ti36hcw39?svg=true)](https://ci.appveyor.com/project/srz-zumix/iutest-k0od5)
   1. move local workspace
   1. cd ./.ci/osdn
   1. bundle install
   1. osdn login
   1. sh release.sh vX.XX.X  
      ```
      v1.17.0
      [INFO] Save variables to .osdn.vars
      [INFO] New release has been created.
      #71920 v1.17.0 (hidden, 0 files)
        https://osdn.net/projects/iutest/releases/71920
      ```
   1. Open link https://osdn.net/projects/iutest/releases/XXXXX and Edit release
   1. Select RELEASENOTE and CHANGELOG
   1. Publish!
1. Deploy NuGet
   1. [![Build status](https://ci.appveyor.com/api/projects/status/dcbk0f1ksgbdfbkm?svg=true)](https://ci.appveyor.com/project/srz-zumix/iutest-qu79a)
