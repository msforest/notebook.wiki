<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [git commit](#git-commit)
  - [none](#none)
  - [-m \<msg>, --message=\<msg>](#-m-%5Cmsg---message%5Cmsg)
  - [--amend](#--amend)
  - [-C \<commit>, --reuse-message=\<commit>](#-c-%5Ccommit---reuse-message%5Ccommit)
  - [-c \<commit>, --reedit-message=\<commit>](#-c-%5Ccommit---reedit-message%5Ccommit)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# git commit

运行此命令时，会依次经历如下 hooks

![git commit hook](dist/git-commit-hook.png)

`git config commit.template filename` 如果设置了此命令，编辑器打开之前会先读取模板文件信息

运行过程中会生成一个临时文件`.git/COMMIT_EDITMSG`，保存关闭编辑器时，内容会写入到临时文件中，然后读取 `commit-msg`钩子，此钩子会在编辑器关闭之后读取。

## none

什么参数都不写的话，会开启一个 vi 编辑器进行填写

## -m \<msg>, --message=\<msg>

不开启新窗口，直接添加 message

## --amend

修改上一次 commit 的 message，此时打开 vi 编辑器进行修改；可结合 `-m`修改；commit-id 会更新

## -C \<commit>, --reuse-message=\<commit>

复用某个 commit 的 message

## -c \<commit>, --reedit-message=\<commit>

重新打开编辑器进行修改
