### 環境構築資料

https://qiita.com/Hashimoto-Noriaki/items/e98352f526cffcec1fa7

### 1.ディレクトリ作成と移動
```
mkdir calender-project
 cd calender-project
```

### 2.next.jsの新規作成
```
npx create-next-app@latest nextjs-calendar-project --typescript

npm does not support Node.js v15.4.0
You should probably upgrade to a newer version of node as we
can't make any promises that npm will work with this version.
You can find the latest version at https://nodejs.org/
✔ Would you like to use ESLint? … No / Yes
✔ Would you like to use Tailwind CSS? … No / Yes
✔ Would you like to use `src/` directory? … No / Yes
✔ Would you like to use App Router? (recommended) … No / Yes
✔ Would you like to customize the default import alias (@/*)? … No / Yes
Creating a new Next.js app in /Users/hashimotonoriaki/git/calender-project/nextjs-calendar-project.

Using npm.

Initializing project with template: app-tw 


Installing dependencies:
- react
- react-dom
- next

Installing devDependencies:
- typescript
- @types/node
- @types/react
- @types/react-dom
- postcss
- tailwindcss
- eslint
- eslint-config-next

npm does not support Node.js v15.4.0
You should probably upgrade to a newer version of node as we
can't make any promises that npm will work with this version.
You can find the latest version at https://nodejs.org/
#省略
Success! Created nextjs-calendar-project at /Users/hashimotonoriaki/git/calender-project/nextjs-calendar-project
```

- 補足
```
npx create-next-app@latest アプリ名 --typescript
```
srcディレクトリ作成

### 3.サーバー起動
```
cd nextjs-calendar-project 
npm install
npm run dev
```
http://localhost:3000

