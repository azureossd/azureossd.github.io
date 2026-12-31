---
title: "Node.js 12 applications failing by Optional chaining"
author_name: "Edison Garcia"
tags:
    - Nodejs
    - Azure App Service on Linux
categories:
    - Nodejs
    - Deployment 
header:
    teaser: /assets/images/nodelinux.png
toc: true
toc_sticky: true
date: 2022-09-06 12:00:00
---

Node.js version 14 has included [Optional Chaining (**?.**) operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining) as part of the [updates/hightlights](https://nodejs.medium.com/node-js-version-14-available-now-8170d384567e), which enable JavaScript developers to read the value of a property located deep within a chain of connected objects without having to check that each reference in the chain is valid.

This change can be affecting **Node.js <=12 applications** which have npm modules dependencies that are implementing optional chaining in their code.

![Nodejs12-chaining-operator](/media/2022/09/chaining-operator-node-12.png) 

(*Screenshot taken from https://node.green*)

Some scenarios are described below: 

# npx serve -s

In the original example, `npx serve -s` fetched `serve` 14 because it was not installed locally. Running it with Node.js 12 produced this error:

```shell
npx serve -s
npx: installed 91 in 29.345s
file:///root/.npm/_npx/108/lib/node_modules/serve/build/main.js:130
      url.port = url.port ?? "3000";
                           ^
SyntaxError: Unexpected token '?'
    at Loader.moduleStrategy (internal/modules/esm/translators.js:140:18)
    at async link (internal/modules/esm/module_job.js:42:21)
```

## Mitigation

Node.js 12 and 14 have both reached end of life. Do not pin an old `serve` release to keep using Node.js 12. Choose a [supported Node.js runtime for App Service on Linux](https://learn.microsoft.com/en-us/azure/app-service/configure-language-nodejs), update the build to use the same major version, and rebuild and redeploy the app. Check the dependencies' `engines.node` requirements when selecting the runtime.

# Other scenarios

You can find other issues reported by the community: 

- [eslint-plugin-next ](https://github.com/vercel/next.js/issues/38530)
- [Next.js issue](https://github.com/vercel/next.js/pull/36978)
- [Remix framework](https://github.com/remix-run/remix/issues/2400)
- [WebPack 4 issue](https://github.com/webpack/webpack/issues/10227)