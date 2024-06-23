### コンテンツ部分を作成
```pages/TopPage.tsx
import React from 'react'

export const TopPage = () => {
    return (
      <div className="relative">
        <header className="line-height:50px; fixed top-0 left-0 right-0">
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
        <main>
            <div>
                <h1>スケジュール管理</h1>
                <p>
                    お互いのスケジュールを管理するアプリです
                </p>
                <div>
                    <button>
                        ログイン
                    </button>
                </div>
            </div>
        </main>
      </div>
    );
}

export default TopPage;
```

<img width="1438" alt="スクリーンショット 2024-06-24 0 31 21" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/7eb6e305-61e4-43d5-8e9a-5f94795065ba">


### コンテンツ部分をスタイリング
その前に****ヘッダーが透過している***ので、```bg-whiteにてヘッダーの背景色を白```に

```src/pages/TopPage.tsx
 <header className="bg-white leading-[50px] fixed top-0 left-0 right-0">
        <div className="container mx-auto flex justify-between">
```

<img width="1435" alt="スクリーンショット 2024-06-24 0 50 28" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/deada0dd-a30b-466a-a565-39975aa8c3c6">


### ヘッダー部分をfixedとしているので、コンテンツ部分にヘッダー分の余白
***leading-[50px](line-height:50px;)***としているので、***pt-[50px]（padding-top: 50px）***とします。

```src/pages/TopPage.tsx
 <main className="pt-[50px]">
```

<img width="1437" alt="スクリーンショット 2024-06-24 0 48 20" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/a77e8ecc-cb2b-464b-92fe-59ef1192be48">

### コンテンツ部分全体に背景色
背景色はグラデーションをつける。
```bg-gradient-to-r```とすることで、***左から右にグラデーションをつける***
```from-lime-100、to-lime-200```とすることで、***1番左側がlime-100の色***となり、
***1番右側がlime-200の色***となるようにグラデーションをつける

```src/pages/TopPage.tsx
      <main className="pt-[50px] bg-gradient-to-r from-lime-100 to-lime-200">
```

<img width="1437" alt="スクリーンショット 2024-06-24 0 45 28" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/5b6b510b-49c5-45a2-81e5-89e3ffa62dc4">

#### コンテンツの要素を画面の高さいっぱいにする
```h-screen(height: 100vh)を使用```

```src/pages/TopPage.tsx
 <main className="pt-[50px] bg-gradient-to-r from-lime-100 to-lime-200　h-screen">
```

#### Topページのタイトルと内容の部分をスタイリング
```src/pages/TopPage.tsx
 <div className="text-center">#追加
          <h1>スケジュール管理APP</h1>
          <p>お互いのスケジュールを管理するアプリです</p>
          <div>
            <button>ログイン</button>
          </div>
        </div>
```

<img width="1399" alt="スクリーンショット 2024-06-24 0 55 21" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/79960d75-4eaf-4d89-afc4-d6edff8b883b">

### タイトル
```text-7xl(font-size: 72px)```を使用し、***先ほど作成したlogoを使用***

```src/pages/TopPage.tsx
<h1 className="text-7xl logo">スケジュール管理APP</h1>
```
<img width="1430" alt="スクリーンショット 2024-06-24 1 01 09" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/74bde9f8-639a-4435-a1f6-78d9d6bbaacc">

### 文章
タイトルとスペースを開けるため、***pt-[10vh](padding-top: 10vh)***を使用し、***text-5xl(font-size: 48px)を使用***

```src/pages/TopPage.tsx
 <p className="pt-[10vh] text-5xl">お互いのスケジュールを管理するアプリです</p>
```

<img width="1438" alt="スクリーンショット 2024-06-24 1 01 49" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/a16ce310-059a-47f6-9d1a-54b041ab183e">


### ログインのボタン
ボタンは***bg-lime-800 text-white p-4 text-lg rounded-lg***

```src/pages/TopPage.tsx
 <div className="pt-[20vh]">
            <button className="bg-lime-800 text-white p-4 text-lg rounded-lg">
              ログイン
            </button>
          </div>
```

<img width="1425" alt="スクリーンショット 2024-06-24 1 13 35" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/16e00e67-6f30-4a8a-8b18-42dec7e0332c">


#### コンテンツ全体が上部によっているので、縦方向の中央に寄せる
***親要素***にて```display: flex```として、***子要素を横並び***にして、```flex-direction: columnで要素を縦方向に並べる```ようにし、
```justify-content: centerで縦方向の中央寄せ```、```align-items: centerで横方向の中央寄せ```を実現。
これらを***tailwindcss***にて、```flex flex-col justify-center items-center```を使用。

```src/pages/TopPage.tsx
 <main className="pt-[50px] bg-gradient-to-r from-lime-100 to-lime-200 h-screen flex flex-col justify-center items-center">
```

<img width="1439" alt="スクリーンショット 2024-06-24 1 10 39" src="https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/e11c151f-a236-4895-8669-23ed781af5a1">






