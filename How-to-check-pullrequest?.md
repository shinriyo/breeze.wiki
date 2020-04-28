# check out the command

https://help.github.com/ja/github/collaborating-with-issues-and-pull-requests/checking-out-pull-requests-locally

```
git fetch origin pull/ID/head:BRANCHNAME
```

`ID` is pullrequest name

## Example

https://github.com/shinriyo/breeze/pull/32

# run test code

## install
```
fisher add jorgebucaran/fishtape
```
```
fisher add matchai/fish-mock
```
## run

```
cd test
fishtape ./gs_test.fish
```

# LGTM services

- http://lgtmoon.herokuapp.com/
- https://lgtm.fun/
- https://www.lgtm.app/