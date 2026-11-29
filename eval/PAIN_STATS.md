# How long a customer waits for a person: TechnoTochka's Telegram bot, 13-20 Nov 2026

Eight days of logs from the tt.ua Telegram bot, used with the shop's permission. The numbers come from `tools/pain_stats.py`; its raw output is `pain_stats.json` next to this file. There is no personal data in this file.

## Result

When the bot hands a customer to a person, the customer waits **102 minutes (median)** for the manager's first message in the chat. The 75th percentile is **814 minutes**, about 13.5 hours. Of 66 hand-offs in the week, 30 have no manager reply in the chat at all.

| Measure | Value |
|---|---|
| Chat-days (one chat on one day; summed over 8 days) | 267 |
| ...with a hand-off to a manager | 99 (37%) |
| Unique chats over 8 days | 211 |
| ...with a hand-off | 71 (34%) |
| Hand-offs that fired inside the 13-20 Nov window | 66 |
| ...the manager later wrote in the chat | 36 |
| ...no manager reply in the log | 30 |
| **Wait: customer's last message to the manager's first reply, median** | **101.9 min** |
| **Same, 75th percentile** | **813.6 min** |
| Same, 90th percentile | 2714.5 min (about 45 hours) |
| Min / max | 9.3 min / 7552.8 min (5.2 days) |
| Answered within 30 minutes | 3 of 36 |
| Waited over an hour / over 3 hours | 64% / 36% |

So "37%" in the README means 37% of chat-days (99 of 267). Counted by unique chats it is 34% (71 of 211).

## What else the logs show

- The bot itself waits before calling a person: from the customer's last message to the hand-off, median 30.6 minutes (the bot's own alert says "the customer has waited 31 min without an answer"). After the hand-off, the first manager message takes another 63.2 minutes (median; 75th percentile 425.4 minutes).
- Working hours matter a lot. Customers who wrote while the pickup point was open (Mon-Fri 9:00-19:00, Sat 9:00-18:00) waited 97.7 minutes median (29 cases). Outside those hours, 643.4 minutes median (7 cases).
- For comparison, on the 30 product questions in our eval set (`questions.json`), managers replied faster: median 5.4 minutes, 75th percentile 24.8, 90th percentile 126.5. In 13 of those 30 the bot had answered first, but the answer still needed a person (an exact date, stock in a given city, what is in the box).

## Method

1. Window: 13 Nov 2026 00:00 to 21 Nov 2026 00:00, Kyiv time (UTC+2).
2. A "chat-day" is one chat in one day's log dump. A chat active on three days counts three times, which is why unique chats are shown separately.
3. "With a hand-off": the record has a non-empty `escalations` list. The dump keeps only the latest hand-off per chat.
4. A hand-off event is a unique pair (chat_id, escalated_at). 8 records fired before 13 Nov (old hand-offs in long chats) and are left out of the wait.
5. For each event: the customer's last message at or before the hand-off, then the first message from the manager after it.
6. Wait = manager reply time minus that customer message time, in minutes. Percentiles use linear interpolation (numpy's default); see `pct` in `pain_stats.py`.
7. Hand-offs with no manager reply in the log get no number and are not in the median. They are listed separately.

## What these numbers don't tell you

- The 30 unanswered hand-offs are probably not 30 abandoned customers. Only 7 of them end with a question mark. Many fired on "thanks" or a goodbye, and some were likely closed by phone, which the chat log can't see.
- The 102-minute median probably overstates the delay on live product questions. It also covers documents, accounting and returns, where the manager waits for another department; the longest waits (3-5 days) are of that kind. On the 30 product questions the delay is much shorter, see above.
- Hand-offs on 20 Nov had less than a day of data after them. 3 of the unanswered ones are like that, which barely moves the result.
- We can't see how many questions managers closed by phone or in another messenger.
