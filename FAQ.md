Recent issues, problems and questions

## How to upgrade or reinstall the mango-cli

Because of native dependencies update often breaks and the best way is to install a fresh copy

```sh
npm uninstall -g mango-cli
npm install -g mango-cli
```

## Installation failed first time, then worked but mango-cli doesn't build

You didn't complete the installation properly. Please reinstall.

## I did update Node.js and mango-cli doesn't work

Different Node versions aren't binary compatible (yet) so all native dependencies will break and need to be recompiled against used version. The quickest way is to reinstall mango-cli after every Node update.