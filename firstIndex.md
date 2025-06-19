### コード
```tsx
 const scheduleList = getScheduleList()
    scheduleList.forEach((schedule) => {
      const firstIndex = newDateList.findIndex((oneWeek) =>
        oneWeek.some((item) => isSameDay(item.date, schedule.date))
      )
      if (firstIndex === -1) return;
      const secondIndex = newDateList[firstIndex].findIndex((item) =>
        isSameDay(item.date, schedule.date)
      )

      newDateList[firstIndex][secondIndex].schedules = [
        ...newDateList[firstIndex][secondIndex].schedules,
        schedule,
      ]
    })

    setDateList(newDateList)
```

<img width="954" alt="スクリーンショット 2025-06-19 10 31 27" src="https://github.com/user-attachments/assets/58825a08-aebb-4345-a879-37a6d080f9f6" />

### 🔸 分解して詳しく説明
```tsx
const scheduleList = getScheduleList()
```
```scheduleList```は全てのスケジュール（```Schedule[]```）を取得する

```tsx
scheduleList.forEach((schedule) => {
  ...
})
```
- 各スケジュールに対してループ
- 1件ずつ```schedule.date```を使って、該当する日付を探す

```tsx
const firstIndex = newDateList.findIndex((oneWeek) =>
  oneWeek.some((item) => isSameDay(item.date, schedule.date))
)
```
```schedule.date```に一致する日付が***どの週（oneWeek[]）***にあるかを探す
一致する週が見つかれば```firstIndex```にその週のインデックスを返す
見つからなければ```-1```

```tsx
if (firstIndex === -1) return;
```
- ***見つからなかった場合はスキップ（そのスケジュールは無視）***

```tsx
const secondIndex = newDateList[firstIndex].findIndex((item) =>
  isSameDay(item.date, schedule.date)
)
```
- その週の中で、スケジュールの日付と一致する「曜日（その週の何日目）」を探す
- それが見つかれば、その日のインデックスを取得

```tsx
newDateList[firstIndex][secondIndex].schedules = [
  ...newDateList[firstIndex][secondIndex].schedules,
  schedule,
]
```
該当日の```schedules```配列に```schedule```を追加
```...```スプレッド構文で、既存の予定を保ちつつ新しい予定を追加

<img width="567" alt="スクリーンショット 2025-06-19 10 47 59" src="https://github.com/user-attachments/assets/4fb05838-f72e-496c-8aae-b9961b63079b" />

<img width="863" alt="スクリーンショット 2025-06-19 10 48 15" src="https://github.com/user-attachments/assets/3660e042-2cc8-4d7c-803b-97d3b0f58cf2" />

<img width="685" alt="スクリーンショット 2025-06-19 10 48 25" src="https://github.com/user-attachments/assets/d1dd04b0-210a-4535-bc7d-b11b80fac309" />













