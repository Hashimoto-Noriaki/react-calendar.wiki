```src/providers/LoginUserProvider.tsx
//型の定義部分 この2つを セットでコンテキストに渡すための型
export type LoginUserContextType = {
    loginUser: LoginUserType;//loginUser: 現在ログインしているユーザーの情報（id, name）
    setLoginUser: (user: LoginUserType) => void;//setLoginUser: その情報を更新するための関数
}

//初期値は undefined（使うときに「Provider で囲まれていない」ミスを検出できる）createContextはグローバルに使える値を定義
export const LoginUserContext = createContext<LoginUserContextType | undefined>(undefined);
```


<img width="958" alt="スクリーンショット 2025-06-01 22 13 59" src="https://github.com/user-attachments/assets/eb40767a-b6eb-40ac-ab6c-897b56c14658" />
