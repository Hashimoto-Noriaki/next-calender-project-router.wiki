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


