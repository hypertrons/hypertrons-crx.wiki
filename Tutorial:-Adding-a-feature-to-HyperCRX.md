> As discussed in [#548](https://github.com/hypertrons/hypertrons-crx/pull/548) and its related issues, HyperCRX adopts a specifically designed mechanism to load all of its features. The feature loading mechanism is well explained in our latest paper _[HyperCRX: A Browser Extension for Insights into GitHub Projects and Developers](https://github.com/hypertrons/hypertrons-crx/files/14752551/HyperCRX__A_Browser_Extension_for_Insights_into_GitHub_Projects_and_Developers.Camera.ready.pdf)_ which was accepted by [ICSE 2024](https://conf.researchr.org/track/icpc-2024/icpc-2024-tool-demonstration?). So in this tutorial, we will not delve into the details of the feature loading mechanism. If you have any questions about this mechanism, please read the relevant [source code](https://github.com/hypertrons/hypertrons-crx/blob/master/src/feature-manager.ts) and the paper aforenamed.

## 案例介绍

在这篇教程中，你将通过一个教学案例学会如何为HyperCRX开发一个叫做colorful-calendar的新特性。这个特性用于改变GitHub用户Profile页面的日历图格子的颜色。

## 手把手教程

废话不多说，让我们开始吧！

#### 0. 准备工作
准备好开发环境Node.js Yarn 配置NPM源；如何运行项目；使用Chrome X-lab账号；开发前先创建Git分之；……

#### 1. 为新特性创建一个目录和一个index.tsx文件
在HyperCRX的项目中，`src/pages/ContentScripts/features`目录包含了所有特性的源码。在该目录下，每个特性都对应着一个目录，并且目录名就是特性的名称。因此，我们要为colorful-calenda这个特性创建一个同名的新目录。

<div align="center">
  <img width="763" alt="image" src="https://github.com/hypertrons/hypertrons-crx/assets/32434520/bca1010a-7445-45cc-a348-01a70f1b044a">
</div>


创建目录后，我们要在特性目录中创建一个名为index.tsx的新文件，所有特性的目录下都有index.tsx文件，这个文件是特性的入口文件。我们将下面代码填入文件中（对此段代码的解释会在后文中展开）：

```typescript
import features from '../../../../feature-manager';

import * as pageDetect from 'github-url-detection';

const featureId = features.getFeatureID(import.meta.url);

const init = async (): Promise<void> => {
  console.log('init colorful-calendar');
};

const restore = async () => {
  console.log('restore colorful-calendar');
};

features.add(featureId, {
  asLongAs: [pageDetect.isUserProfile],
  awaitDomReady: false,
  init,
  restore,
});
```

在创建了特性目录和index.tsx文件后，我们在`src/pages/ContentScript/index.ts`中引入该特性，如下所示：

```typescript
// 省略其他已有特性的 import
// ...
import './features/colorful-calendar';
```

在此文件中引入新特性后，需要杀掉开发进程并重新运行`yarn run start`来生成新的特性列表，原因请见[feature-loader.cjs](https://github.com/hypertrons/hypertrons-crx/blob/master/utils/features-loader.cjs)。之后，在浏览器chrome://extensions/页面中点击按钮重载HyperCRX扩展程序，然后打开HyperCRX的选项页面，你将发现colorful-calendar已经出现在特性列表中并处于启用状态：

<div align="center">
  <img width="700" alt="image" src="https://github.com/hypertrons/hypertrons-crx/assets/32434520/83fbbe4f-34e6-4a07-a6e2-9394df2398de">
</div>

请再访问你的GitHub主页，并打开Chrome DevTools，如果你发现控制台中输出了“init colorful-calendar”，那么恭喜你成功迈出了第一步！

<div align="center">
  <img width="800" alt="image" src="https://github.com/hypertrons/hypertrons-crx/assets/32434520/3d4b1039-1016-4dc0-96a6-161e304980d6">
</div>
