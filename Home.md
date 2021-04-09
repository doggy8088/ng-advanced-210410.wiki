# 部署到 GitHub Pages 的方法

```sh
ng add angular-cli-ghpages
ng deploy --base-href=/ng-advanced-210410/
```

# ng update

```sh
git clone https://github.com/coolrare/skb200318.git
cd skb200318
npm install

ng update
ng update @angular/cli @angular/core rxjs
ng update @angular/cli @angular/core rxjs --force

ng version

git remote -v
git remote set-url origin https://github.com/coolrare/ng-advanced-210410.git
git remote -v
```