### 1
**libs は「ライブラリ的な役割の共通ロジックやユーティリティをまとめる場所」**です。

### React アプリにおける libs の位置づけ
<img width="915" alt="スクリーンショット 2025-06-14 12 22 45" src="https://github.com/user-attachments/assets/13c9c9d7-ee2e-4d19-bab7-d8fec9db8a67" />

<img width="908" alt="スクリーンショット 2025-06-14 12 23 08" src="https://github.com/user-attachments/assets/7e2467cd-d178-4c20-80e1-289fc3049495" />

### 🚀 使い方の例
```libs/dateUtils.ts
import { format } from "date-fns";

export const formatYMD = (date: Date) => format(date, "yyyy-MM-dd");
```

```components/SomeComponent.tsx
import { formatYMD } from "../libs/dateUtils";

const today = formatYMD(new Date());
```

<img width="970" alt="スクリーンショット 2025-06-14 12 24 23" src="https://github.com/user-attachments/assets/3aedbe59-b14c-48bc-b0d6-42dc66e97469" />


