```src/providers/LoginUserProvider.tsx
//型の定義部分 この2つを セットでコンテキストに渡すための型
export type LoginUserContextType = {
    loginUser: LoginUserType;//loginUser: 現在ログインしているユーザーの情報（id, name）
    setLoginUser: (user: LoginUserType) => void;//setLoginUser: その情報を更新するための関数
}

//初期値は undefined（使うときに「Provider で囲まれていない」ミスを検出できる）createContextはグローバルに使える値を定義
//React の Context（共有データの仕組み）を定義して初期化している処理
export const LoginUserContext = createContext<LoginUserContextType | undefined>(undefined);

// LoginUserProvider 実際の状態（ユーザー情報）を管理し、アプリ全体に配布 
//LoginUserProvider とは？ React の コンポーネント
役割は：「ログイン中のユーザー情報を管理して、アプリ全体に共有するための親コンポーネント」
export const LoginUserProvider = ({ children }: { children: ReactNode }) => {
    const [loginUser, setLoginUser] = useState<LoginUserType>({
        id:0,
        name:"",
    });
}

<LoginUserContext.Provider value={ loginUser,setLoginUser}>
            {children}
        </LoginUserContext.Provider>
```

<img width="958" alt="スクリーンショット 2025-06-01 22 13 59" src="https://github.com/user-attachments/assets/eb40767a-b6eb-40ac-ab6c-897b56c14658" />

<img width="902" alt="スクリーンショット 2025-06-01 22 34 43" src="https://github.com/user-attachments/assets/d7e0fb8f-e594-4d6d-9e17-da94c38af577" />

<img width="999" alt="スクリーンショット 2025-06-01 22 35 06" src="https://github.com/user-attachments/assets/54d13c46-15fb-49dc-b410-8b63be6cc580" />

<img width="929" alt="スクリーンショット 2025-06-01 22 36 08" src="https://github.com/user-attachments/assets/c5cf9600-5433-4e72-8291-9a86765e9d28" />

<img width="965" alt="スクリーンショット 2025-06-01 22 36 28" src="https://github.com/user-attachments/assets/ed95f414-4635-432d-9786-280b208384c0" />

### return
***Reactの Context API を使って、loginUser と setLoginUser をアプリ全体に共有（提供）している処理***です。
```tsx
return (
  <LoginUserContext.Provider value={{ loginUser, setLoginUser }}>
    {children}
  </LoginUserContext.Provider>
);
```
<img width="846" alt="スクリーンショット 2025-06-01 22 55 00" src="https://github.com/user-attachments/assets/21e4dd8f-bf8d-4d9c-8bc4-a23cac212d3b" />

<img width="926" alt="スクリーンショット 2025-06-01 22 55 59" src="https://github.com/user-attachments/assets/e768b1f4-798d-4444-a0e1-b0653a7f507f" />

<img width="884" alt="スクリーンショット 2025-06-01 23 01 20" src="https://github.com/user-attachments/assets/edb0bbf0-95ba-4c52-9f51-e206343aa437" />









