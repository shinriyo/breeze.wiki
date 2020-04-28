## add tag

```
git tag -a 0.2.0 -m 'my version 0.2.0'
```

## apply

```
$ git push origin 0.2.0
```

or

```
$ git push origin --tags
```

## remove

```
$ git tag -d 0.2.0
$ git push origin :0.2.0
```
or
```
$ git push --delete origin 0.2.0
```