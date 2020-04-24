
Source packages could be built using mock-scm plugin:
```
    mock -r fedora-qbs.cfg --buildsrpm --scm-enable -scm-option package=pkgname
```
* _fedora-qbs.cfg_ - mock configuration (example in current repo)
* _pkgname_ - name of the directory in the current repo

Binary packages could be built with mockchain:
```
    mockchain -r fedora-qbs.cfg --rebuild [srpm name] [srpm name]...
```
