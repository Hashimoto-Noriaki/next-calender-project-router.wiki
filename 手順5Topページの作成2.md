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
TopPage.tsxを編集していきます。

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



