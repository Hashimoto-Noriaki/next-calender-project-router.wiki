Atomic Designは、コンポーネントの粒度に応じて、5つのディレクトリに分けて取り扱っていく設計手法になります。分けるディレクトリ名は決まっており、小さい順から

- ***atoms***
- ***molecules***
- ***organisms***
- ***templates***
- ***pages***

の5つになります。

画像

![image](https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/87fe15a4-e93f-472c-a8c2-5c2902b336a1)

### atoms
最小単位のコンポーネントを格納します。入力欄やボタン等にあたります。

![image](https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/64d114e2-2de5-47e3-881a-feef15c2ee14)

### molecules
atomsを組み合わせたグループで、フォームのラベルと入力欄を組み合わせたもの等になります。

次のorganismsと違うところとして、ドメイン（サービス）の知識を持っていないことになります。

![image](https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/509d083f-0331-47a6-b4ec-e3298b9f6e81)


### organisms
atomsやmoleculesを組み合わせて、特定の意味合いを持った集合体になります。こちらはドメインの知識を持っており、ヘッダーやフッターに当たります。

![image](https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/83e7bb5c-de0a-443a-8bfb-9330fda60ae1)


### templates
atomsやmolecules、organismsを組み合わせて、ページ全体のレイアウトを構築するものになります。


![image](https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/cf302e3b-ecb8-4065-a6b6-b42fc690e4f4)

### pages
templatesをより具体化させて、ユーザーに最終的に見せるページになります。

![image](https://github.com/Hashimoto-Noriaki/next-calender-project/assets/73786052/56205655-1258-4ada-91df-851804f44384)





