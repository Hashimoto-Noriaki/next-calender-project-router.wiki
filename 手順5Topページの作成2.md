### AtomicDesign

https://github.com/Hashimoto-Noriaki/next-calender-project/wiki/AtomicDesign

### atomic designにてコンポーネントを設計
***src配下にcomponentsディレクトリを作成***し、***components配下にあとatoms***,
***molecules、organisms、templates、pagesディレクトリを作成***。

そして、***pagesディレクトリに、TopPage.tsxを作成***。***pagesをcomponentsに移動***。
```
src/
    components/
        atoms/
        molecules/
        organisms/
        templates/
   pages/
       TopPage.tsx
```
TopPage.tsxを編集していきます。src配下にpagesを作成。appは不要なので削除

VSCodeの場合、rafcと入力しEnterを押すと、以下のようなテンプレートが出力されるかと思います。
ちなみに一行目に***import React from 'react'***は昔のversionの際に必要な記述っだったのですが、現在では不要ですので、削除でいい。

### header部分を作成
ヘッダーの左側にロゴを表示し、右側にナビゲーションメニューを配置するような構成にします。

```pages/TopPage.tsx
export const TopPage = () => {
  return (
    <div>
      <header>
        <div>
          <p>スケジュール管理APP</p>
          <nav>
            <ul>
              <li>ご利用方法</li>
              <li>ログイン</li>
            </ul>
          </nav>
        </div>
      </header>
    </div>
  )
}
```
こちらでブラウザにて確認しましょう。動作確認する際は以下二つを実行するようにしましょう。
```
npm run dev
```
```
npx tailwindcss -i ./src/styles/index.css -o ./src/styles/output.css --watch
```
<img width="642" alt="スクリーンショット 2024-06-23 23 20 46" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/ef0cdc9f-7fa7-4683-a833-f7776324a12b">


ブラウザにて以下のように確認できるかと思います。destyle.cssにてタグのデフォルトのcssが全て消えているかと。
ではこちらにtailwindcssを当てる。

ますは、ロゴとナビゲーションメニューを横並びにして、各ナビゲーションメニューを横並びに。

 class名を調べる際は、以下サイトの左上の検索欄から変更したいプロパティ名から検索するのが良い。

https://tailwindcss.com/docs/installation

横並びにする際は、class名にflexを使用します。

```pages/TopPage.tsx
import React from 'react'

export const TopPage = () => {
  return (
    <div>
        <header>
            <div className="flex" >#追加
                <p>スケジュール管理App</p>
                <nav>
                    <ul className='flex'>#追加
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
こちらで横並びに。

### ロゴとナビゲーションメニューの間にスペースを開けて、左右に配置。
***cssでいうjustify-content: space-betweenをしたいので、こちらはjustify-betweenを使用***します。

```pages/TopPage.tsx
import React from 'react'

export const TopPage = () => {
  return (
    <div>
        <header>
            <div className="flex justify-between" >#追加
                <p>スケジュール管理App</p>
                <nav>
                    <ul className='flex'>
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

***ナビゲーションメニューの方は、各メニューの間をgap-5(gap: 20px)てスペースを空ける***。

```pages/TopPage.tsx
import React from 'react'

export const TopPage = () => {
  return (
    <div>
        <header>
            <div className="flex justify-between" >
                <p>スケジュール管理App</p>
                <nav>
                    <ul className='flex gap-5'>#追加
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









