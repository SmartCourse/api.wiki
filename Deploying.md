Deploy procedure for master releases

```sh
git checkout dev
git fetch && git pull origin dev
git checkout master
git pull origin master
git reset --hard dev 
git tag [TAG]
git push origin master --force --tags
```

