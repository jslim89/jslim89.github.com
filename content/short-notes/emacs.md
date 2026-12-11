---
title: Emacs
url: /short-notes/emacs/
date: 2020-05-23T21:13:51+08:00
comments: false
---

https://www.gnu.org/software/emacs/

#### Install package

Edit the file in **~/.emacs.d/init.el**, add the following line

```el
(require-package 'evil)
(require-package 'key-chord)
```

Then run

```sh
$ emacs -nw --debug-init
```

##### Reference:

- [Melpa](http://melpa.org/#/getting-started)
