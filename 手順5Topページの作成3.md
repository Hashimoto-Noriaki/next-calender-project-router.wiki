***コンテンツが画面の左右いっぱいに広がっているので、コンテンツ幅を一定として、左右にスペースを開ける***。

その際に***containerというclass名を使用***。

こちらを使用すると、画面幅が```640px```以内であれば```widthは100%```で、```640px以上ではmax-widthが640px、768px以上ではmax-widthが768px```のように、
レスポンシブ対応されたスタイリンが可能。そして***左右に均等にスペースを開けるために、mx-auto***を使用。

```src/paages/TopPage.tsx
import React from 'react'

export const TopPage = () => {
  return (
    <div>
        <header>
            <div className="container mx-auto flex justify-between" > #追加
                <p>スケジュール管理App</p>
                <nav>
                    <ul className='flex gap-5'>
                        <li>ご利用方法</li>
                        <li>ログイン</li>
                    </ul>
                </nav>
            </div>
        </header>
    </div>
   )
}

export default TopPage;

```


こちらでブラウザで確認すると、以下のように左右に左右に均等にスペースが空いていることが確認できます。また、画面を左右に大きくしたり小さくした際にコンテンツ幅が変化することが確認できるかと思います。

<img width="1395" alt="スクリーンショット 2024-06-23 23 52 05" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/0d4a84d7-870b-473b-83a5-8d33091f1469">

次に、***ヘッダーを上下に中央寄せにして、上下に均等にスペースを開ける***際に、
***leading-[50px](line-height: 50px)を使用***。ちなみに、プロパティの値に、pxやem等を設定できる場合は、[]を使用することで、自由な値をセットすることができます。

```src/pages/TopPage.tsx
import React from 'react'

export const TopPage = () => {
  return (
    <div>
        <header className="leading-height: 50px">#追加
            <div className="container mx-auto flex justify-between" >
                <p>スケジュール管理App</p>
                <nav>
                    <ul className='flex gap-5'>
                        <li>ご利用方法</li>
                        <li>ログイン</li>
                    </ul>
                </nav>
            </div>
        </header>
    </div>
   )
}

export default TopPage;
```

```src/styles/index.css
@tailwind base;
@tailwind components;
@tailwind utilities;

.logo {
  color          : #ffffff;
  text-shadow    : 
      1px  1px 1px #3f6212,
    -1px  1px 1px #3f6212,
      1px -1px 1px #3f6212,
    -1px -1px 1px #3f6212,
      1px  0px 1px #3f6212,
      0px  1px 1px #3f6212,
    -1px  0px 1px #3f6212,
      0px -1px 1px #3f6212;
}
```
そして、ロゴの部分にclass名を指定します。

```src/pages/TopPage.tsx
import React from 'react'

export const TopPage = () => {
  return (
    <div>
        <header className="leading-height: 50px">
            <div className="container mx-auto flex justify-between" >
                <p className="logo">スケジュール管理App</p>#追加
                <nav>
                    <ul className='flex gap-5'>
                        <li>ご利用方法</li>
                        <li>ログイン</li>
                    </ul>
                </nav>
            </div>
        </header>
    </div>
   )
}

export default TopPage;
```
ナビゲーションメニューに関しては、文字色を変え、tailwindcssは以下リンクのように、デフォルトのカラーパレットがあり、今回はこちらの```Lime```を使用してカラーリング。

https://tailwindcss.com/docs/customizing-colors

### ヘッダー部分を画面を下にスクロールした際も最上部に固定されるように
親要素を```position: relative```として、その要素を```position: fixed```とし、その***子要素を固定する位置を指定***します。
今回の場合は、***上部に固定するので、top: 0、left: 0、right: 0を指定***します。 
以下のように編集します。

```src/pages/TopPage.tsx
import React from 'react'

export const TopPage = () => {
    return (
      <div className="relative">#追加
        <header className="line-height:50px; fixed top-0 left-0 right-0">#追加
          <div className="container mx-auto flex justify-between">
            <p className="logo">スケジュール管理APP</p>
            <nav>
              <ul className="flex gap-5 text-lime-800">
                <li>ご利用方法</li>
                <li>ログイン</li>
              </ul>
            </nav>
          </div>
        </header>
      </div>
    );
}

export default TopPage;
```

<img width="1423" alt="スクリーンショット 2024-06-24 0 08 34" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/34692a22-7e0d-4a7b-b15a-3686b1284033">



