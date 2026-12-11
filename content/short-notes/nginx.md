---
title: Nginx
url: /short-notes/nginx/
date: 2020-05-23T21:13:51+08:00
comments: false
---

https://www.nginx.com/

#### Laragon setup laravel always enforce no trailing slash

To allow optional trailing slash, change the nginx settings

```
rewrite ^([^.]*[^/])$ $1/ permanent;
```
