---
title: 如何发布自己的 NPM 包
lede: 本文介绍如何从零开始发布一个公开的 NPM 包，让任何人都可以直接安装和使用。
date: 2026-11-22
tags: [npm, JavaScript]
---

需要的命令集

```bash
npm view xxx
npm config set registry https://registry.npmjs.org/
cd publish_test
npm whoami
npm adduser
npm publish --access public
npm version patch
npm unpublish @northtowner/publish_test --force
```
