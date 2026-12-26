# TP2 - Answers

## Question 1
The message is:
`Property 'claimed' is missing in type '{ id: string; title: string; place: string; }' but required in type 'Item'.`

TypeScript complains because we added `claimed: boolean` to the `Item` type, so every `Item` must have this field now. The old `STARTER_ITEMS` in `index.tsx` (and the `newItem` in the old `addItem`) don't have `claimed`, so they are not valid `Item`s anymore.

## Question 2
The counter line shows: `3 items reported · 2 still waiting for their owner` (3 items, and 1 of them is already claimed, the USB-C charger).

The footer shows `Running on android` on the emulator (in the browser it would be `Running on web`). The word comes from `Platform.OS`, which tells on which platform the app is running.

## Question 3
The items state lives in `ItemsProvider`, which wraps the whole `Stack` in `_layout.tsx`, so it is above all the screens. The add screen calls `addItem()` from `useItems()`, which updates the shared state in the provider. The home screen also reads `items` with `useItems()`, so React re-renders it with the new item. Nothing is passed between the screens directly.

## Question 4
The address is `/item/<id>` (for example `/item/42`). The screen reads the `id` from the URL with the hook `useLocalSearchParams`, then finds the item in the context with `items.find((candidate) => candidate.id === id)`.

## Question 5
On the card: it becomes faded (`opacity: 0.6`) and a green `✓ Claimed` badge appears under the place. In the counter line the number of items waiting drops by 1 (for example `3 items reported · 1 still waiting for their owner`).

On an iPhone the switch would be iOS's own switch (green when on, gray when off, different look from Android's Material switch), because React Native's `Switch` uses the native control of each platform.

## Question 6
The browser shows `This item does not exist (anymore).` with a `Back to the list` link, because no item has the id `999`.

The confirmation dialog does not appear in the browser. `Alert.alert` only works on Android and iOS, so on the web pressing `Remove this item` does nothing.

## Exercise 8: navigation map

```
                    tap "+ Report an item"
        ┌──────────────────────────────────────────────┐
        │                                              ▼
  ┌──────────────┐   press Save: addItem()      ┌──────────────────┐
  │ Home  /      │   then router.back()         │ Report an item   │
  │ index.tsx    │ ◄─────────────────────────── │ /add             │
  │              │                              │ add.tsx          │
  │ useItems():  │                              │ useItems():      │
  │ items        │                              │ addItem          │
  └──────────────┘                              └──────────────────┘
        │
        │ tap a card
        ▼
  ┌─────────────────────────────┐
  │ Item  /item/[id]            │
  │ item/[id].tsx               │
  │ useItems(): items,          │
  │ toggleClaimed, removeItem   │
  │                             │
  │ Switch  → toggleClaimed(id) │  stays on the same screen
  │ Remove  → confirmation      │
  │   → removeItem(id) +        │
  │     router.back() → Home    │
  │ item not found              │
  │   → "Back to the list" → /  │
  └─────────────────────────────┘
```

- **Home (`/`, `index.tsx`)** uses `items` from `useItems()`. Tapping `+ Report an item` goes to the add screen. Tapping a card goes to the item screen of that item.
- **Report an item (`/add`, `add.tsx`)** uses `addItem` from `useItems()`. Pressing Save adds the item and `router.back()` returns to Home.
- **Item (`/item/[id]`, `item/[id].tsx`)** uses `items`, `toggleClaimed` and `removeItem` from `useItems()`. The Switch calls `toggleClaimed(item.id)` and stays on the screen. Pressing Remove opens the confirmation, then calls `removeItem(item.id)` and `router.back()` goes back to Home. If the item does not exist, the `Back to the list` link goes to Home.

## Final questions

### 1. Why did the list have to move from index.tsx into a context?
Because state in `index.tsx` is only visible in `index.tsx` and the components inside it. The add screen and the item screen are separate screens in the stack, not children of `index.tsx`, so they could not read `items` or change it. A context placed in `_layout.tsx` wraps all the screens, so every screen can read and update the same list.

### 2. What do the square brackets in item/[id].tsx mean?
`[id]` is a dynamic segment: it matches any value, so `/item/1`, `/item/42` or `/item/abc` all open the same screen, with `id` equal to `1`, `42` or `abc`. The value is read with `useLocalSearchParams`.

### 3. What does router.back() do to the stack?
It removes the screen on top of the stack and goes back to the previous screen (from the add screen or the item screen back to Home). It works like the back button.
