---
title: Cocos2d-x
url: /short-notes/cocos2dx/
date: 2020-05-23T21:13:51+08:00
comments: false
---

https://www.cocos2d-x.org/download

#### Change `Label` font size

```cpp
auto label = Label::createWithTTF("Your text", "helvetica.ttf", 28);

// later on
auto ttfConfig = label->getTTFConfig();
ttfConfig.fontSize = 40; // change to 40 point
label->setTTFConfig(ttfConfig);
```
