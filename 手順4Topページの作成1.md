今回スタイリングは、tailwindcssを用います。以下サイトを参考にインストール

https://tailwindcss.com/docs/installation

最初に以下コマンドを実行し、tailwindcssのライブラリをインストールします。
```
npm install -D tailwindcss
```
次に以下コマンドを実行し、tailwindのセットアップを行います。
```
npx tailwindcss init
```

tailwind.config.jsというファイルが作成
```tailwind.config.js


```
#### グローバルスタイルの設定
```styles/index.css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

#### _app.tsx ファイルでスタイルをインポート
src/pages/_app.tsx を以下のように編集します。
```src/pages/_app.tsx 
import '../styles/destyle.css';
import '../styles/index.css';
import "./styles/output.css"; #追加
import type { AppProps } from 'next/app';

function MyApp({ Component, pageProps }: AppProps) {
  return <Component {...pageProps} />;
}

export default MyApp;
```

#### トップページの作成
src/app/page.tsx を作成して、Tailwind CSSを使ったスタイリングをする
```src/app/page.tsx
import React from 'react';

const Home: React.FC = () => {
  return (
    <div className="bg-gray-100 min-h-screen flex items-center justify-center">
      <h1 className="text-3xl font-bold underline text-center">
        Hello, Next.js with Tailwind CSS!
      </h1>
    </div>
  );
};

export default Home;
```

<img width="1417" alt="スクリーンショット 2024-06-23 19 57 16" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/70e34eba-f634-45f9-9f01-2779c7580905">

#### src/styles/output.cssの中をかく
```
npx tailwindcss -i ./src/styles/index.css -o ./src/styles/output.css --watch
```

styles/output.cssというファイルが作成され、最下部に以下のような記述。
```styles/output.css
.text-3xl {
  font-size: 1.875rem;
  line-height: 2.25rem;
}

.font-bold {
  font-weight: 700;
}

.underline {
  text-decoration-line: underline;
}
```

