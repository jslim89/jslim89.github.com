---
title: "Remove the 1px Shadow From UISearchBar"
date: 2014-07-14T11:56:04+08:00
comments: true
tags: 
- ios
slug: "remove-the-1px-shadow-from-uisearchbar"
---

When I added a `UISearchBar` to `UITableView.tableHeaderView`, it shows a border

![With shadow](/images/posts/2014-07-14-remove-the-1px-shadow-from-uisearchbar/with-shadow.png)

![With shadow zoom](/images/posts/2014-07-14-remove-the-1px-shadow-from-uisearchbar/with-shadow-zoom.png)

So in order to remove the **1px**, just

```obj-c
self.searchBar.layer.borderColor = [UIColor yourColor].CGColor;
self.searchBar.layer.borderWidth = 1;
```

The final result will be

![Without shadow](/images/posts/2014-07-14-remove-the-1px-shadow-from-uisearchbar/without-shadow.png)

![Without shadow zoom](/images/posts/2014-07-14-remove-the-1px-shadow-from-uisearchbar/without-shadow-zoom.png)

_References:_

- [Remove the 1px border under UISearchBar](https://stackoverflow.com/questions/6868214/remove-the-1px-border-under-uisearchbar/6868227#6868227)
