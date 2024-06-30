### TopPage.tsxをリファクタ（コードの整理）をしましょう。

まず、ログインしていない場合、上部のヘッダー部分は共通する部分になりますので、コンポーネントとして切り出す。

```components/templates配下```に```NotLoginLayout.tsxを作成```しましょう。

そして、そちらにmainタグまでの部分を貼り付ける。

```templates/NotLoginLayout.tsx
export const NotLoginLayout = () => {
  return (
    <div className="relative">
      <header className="bg-white leading-[50px] fixed top-0 left-0 right-0">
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
      <main className="pt-[50px] bg-gradient-to-r from-lime-100 to-lime-200 h-screen flex flex-col justify-center items-center">
      </main>
    </div>
  );
}
```

### ```propsとしてchildrenを受け取れるようにし、mainタグ内にchildrenを埋め込む```

```templates/NotLoginLayout.tsx
import { ReactNode } from "react";

type PropsType = {
  children: ReactNode
}

export const NotLoginLayout = ({ children }: PropsType) => {
  return (
    <div className="relative">
      <header className="bg-white leading-[50px] fixed top-0 left-0 right-0">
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
      <main className="pt-[50px] bg-gradient-to-r from-lime-100 to-lime-200 h-screen flex flex-col justify-center items-center">
        {children}
      </main>
    </div>
  );
}
```
### TopPage.tsxにてNotLoginLayoutコンポーネントを作成***。
```pages/TopPage.tsx
import { NotLoginLayout } from "../templates/NotLoginLayout";

export const TopPage = () => {
  return (
    <NotLoginLayout>
      <div className="text-center">
        <h1 className="text-7xl logo">スケジュール管理APP</h1>
        <p className="pt-[10vh] text-5xl">
          お互いのスケジュールを管理するアプリです
        </p>
        <div className="pt-[20vh]">
          <button className="bg-lime-800 text-white p-4 text-lg rounded-lg">
            ログイン
          </button>
        </div>
      </div>
    </NotLoginLayout>
  );
}
```

### button部分は今後使い回すので、コンポーネントとして切り出す
```components/atoms配下```に```PrimaryBtn.tsxを作成```し、```ログインボタン部分を貼り付ける```

ボタンのテキストに関しては、様々な部分にて使い回すのでchildrenとして受け取れるように。
```atoms/PrimaryBtn.tsx
import { ReactNode } from "react";

type PropsType = {
  children: ReactNode
}

export const PrimaryBtn = ({ children }: PropsType) => {
  return (
    <button className="bg-lime-800 text-white p-4 text-lg rounded-lg">
      {children}
    </button>
  );
};
```
### PrimaryBtnコンポーネントをTopPage.tsxにて使用


```pages/TopPage.tsx
import { PrimaryBtn } from "../components/atoms/PrimaryBtn";#追記
import { NotLoginLayout } from "../components/templates/NotLoginLayout";

export const TopPage = () => {
  return (
    <NotLoginLayout>
      <div className="text-center">
        <h1 className="text-7xl logo">スケジュール管理APP</h1>
        <p className="pt-[10vh] text-5xl">
          お互いのスケジュールを管理するアプリです
        </p>
        <div className="pt-[20vh]">
          <PrimaryBtn>ログイン</PrimaryBtn>#追記
        </div>
      </div>
    </NotLoginLayout>
  );
}
export default TopPage;
```









