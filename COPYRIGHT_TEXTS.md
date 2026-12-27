# MaNYGA 2027 — тексты бота

Новая редакция текстов для всех команд и состояний. Бюджет, команды и механика игры без изменений. Приветствие, список участников и назначения используют HTML-разметку Telegram для жирного текста; пользовательский ввод экранируется.

## /start

```text
Hi, {name}! 🎄

MaNYGA is back!

We're doing Secret Santa again this year.

Everyone buys one gift and gets one in return. Kids can join too, even without Telegram. I'll send you your person's name privately once we've drawn names.

🎅🤶 /im_in — Join in
🧸 /add_small_human — Add a kid
👀 /who_are_we — See who's in
🎲 /make_it_random — Draw names (admin only)
🎁 /my_mission — Find out who you're buying for
💬 /help — All the commands

💸 Budget: up to ₪150.
🤫 Keep your person's name a secret until we exchange gifts.
Happy 2027! 🥂
```

## /im_in

**Имя**
```text
🎅🤶 What name should we put on the list? A first name or nickname is fine.
```

**Пожелания**
```text
🎁 Any gift ideas for your Santa? Tell them a little about what you like, or name something you've had your eye on.
Happy with a surprise? Just say so.
```

**Успешная регистрация**
```text
🎉 You're in, {name}!
🎅🤶 Adults: {adult_count} · 🧸 Kids: {kid_count}
```

**Уже зарегистрирован**
```text
✅ You're already on the list as {name}.
```

**Регистрация закрыта**
```text
🔒 We've already drawn names, so registration is closed.
```

## /add_small_human

**Имя**
```text
🧸 What's the kid's name?
```

**Пожелания**
```text
🎁 What would they love to get?
What are they into at the moment? Anything they'd particularly like? 'Surprise me' is fine too.
```

**Успешная регистрация**
```text
🎉 {name} is on the list!
Their Secret Santa assignment will come to you.

🎅🤶 Adults: {adult_count} · 🧸 Kids: {kid_count}
```

**Регистрация закрыта**
```text
🔒 We've already drawn names, so it's too late to add anyone.
```

**Короткое имя (для обеих регистраций)**
```text
Could you give me a name with at least two characters?
```

## /who_are_we

```text
🎄 Who's in?

🎅🤶 Adults:
1. {name}

🧸 Kids:
1. {name} (added by {guardian_name})

Total: {count} little and not-so-little Santas.
```

**Пустой список**
```text
🎄 Nobody's on the list yet.
```

## Назначения (/make_it_random и /my_mission)

🎄 The names are in!

🎅🤶 **Liuba** is **Anna**'s Secret Santa (Gift ideas: Books and good coffee)

🎅🤶 **Misha** is **Max**'s Secret Santa (Gift ideas: Anything LEGO)

🧸 Max is a little Santa without Telegram.

Happy gift hunting! 🎁

Один и тот же шаблон используется для одного и нескольких назначений. Пожелания показываются в скобках только если они указаны; примечание о ребёнке — только если получатель ребёнок.

## /make_it_random — сообщения администратору

```text
Only the admin can draw names.
```

```text
We've already drawn names.
Starting over with /reset will delete registrations and assignments.
```

```text
We need at least two people to draw names.
Ask someone else to join first.
```

```text
🎉 Names have been drawn!
Everyone can check their assignment with /my_mission.

Total participants: {count}
```

```text
Couldn't draw names.
Please try again.
```

## /my_mission — до жеребьёвки

```text
⏳ We haven't drawn names yet.
Check back after the draw.
```

```text
You're not on the list yet.
Use /im_in to join.
```

## /reset

```text
Only the admin can reset the game.
```

```text
All registrations and assignments have been cleared.
The list is open again.
```

## /cancel

```text
No problem. Canceled.
```

## /help

```text
Here's how to play:

/start — About MaNYGA
/im_in — Join the game
/add_small_human — Add a kid without Telegram
👀 /who_are_we — See who's in
🎲 /make_it_random — Draw names (admin only)
/my_mission — See who you're buying for
/reset — Clear the game (admin only)
/cancel — Cancel registration
/help — Show this list

If you're adding kids, you'll get their assignments in this chat too.
```

## Ошибки

```text
❌ Something went wrong. Please try again.
```

```text
❌ Something went wrong. Please try /im_in again.
```

```text
❌ Something went wrong. Please try /add_small_human again.
```
