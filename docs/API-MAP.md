# Q Lounge API map — verified live 2026-12-02

Base: `https://qlounge.io/v1` (same host serves the landing page).
No `/api` prefix. Errors are JSON:

```json
{"code":"VALIDATION_FAILED","message":"Validation failed","requestId":"...",
 "details":[{"field":"answer","code":"maxLength","message":"..."}]}
```

Unknown routes answer `{"code":"NOT_FOUND","message":"Cannot GET /v1/..."}` — that
is how the whole map below was found, by probing and keeping everything that was
not 404.

## Public (no auth)

| Method | Path | Returns |
|---|---|---|
| GET | `/invites/{code}` | `{code, inviterNickname, inviterProfileImageUrl, inviteeReward:"100.00000", inviterReward:"100.00000"}` |
| GET | `/landing/notices` | pinned + items, public notices |
| GET | `/legal/documents` | terms / privacy bodies |

## Auth

| Method | Path | Body | Returns |
|---|---|---|---|
| POST | `/auth/login` | `{email, password}` | `{accessToken, refreshToken, accessTokenExpiresAt, user}` |
| POST | `/auth/refresh` | `{refreshToken}` | same shape |
| POST | `/auth/social/google` | `{idToken}` | same (app sign-in path, not used here) |
| POST | `/auth/logout` | `{refreshToken}` | — |
| POST | `/auth/password/reset` | `{resetTicket, newPassword}` | — |

Access token lifetime observed: ~12 h (`accessTokenExpiresAt` = login + 12 h).
Refresh token is 48 chars and survives past that.

`user` inside login / `GET /auth/me`:

```json
{
  "id":"91862604-...", "email":"...", "nickname":"...", "provider":"local",
  "hasWallet":true, "walletAddress":"0x...", "emailVerified":true,
  "membership":{"uid":"MQX158976707020","level":1,"levelName":"STARTER","xp":5,
                "maxLevel":10,"nextLevelName":"LEARNER","nextLevelXp":99,
                "pointMultiplier":"1.0000"},
  "point":{"balance":"255.00000","available":"55.00000","locked":"200.00000"},
  "notifications":{"unreadCount":3}, "notices":{"unreadCount":3},
  "isAppAdmin":false, "language":"en", "pendingAgreements":[],
  "createdAt":"2026-12-02T04:02:01.659Z"
}
```

## Attendance (daily check-in)

| Method | Path | Body | Returns |
|---|---|---|---|
| GET | `/attendance/today` | — | `{localDate, dayEndsAt, question:{id,body}, checkedIn, streakDays, streakMilestoneEarned, monthChecked, monthDays, monthPoints, monthXp}` |
| POST | `/attendance/check-in` | `{answer}` | 201 `{localDate, streakDays, pointsAmount:"20.00000", xpAmount:2, bonusPointsAmount}` |
| GET | `/attendance/calendar?from=YYYY-MM-DD&to=YYYY-MM-DD` | — | `{checkedDates:[...]}` |

Measured: `answer` is free text, max 500 chars, **not validated** against the
question. Any non-empty string scores. Sending a real-looking sentence is a
cosmetic choice, not a requirement.

## Community posts (points per post)

| Method | Path | Returns |
|---|---|---|
| GET | `/community/posts?page=1&pageSize=50` | `{items:[{id,title,body,thumbnailUrl,xUrl,readCount,read}], page, pageSize, total}` |
| POST | `/community/posts/{id}/read` | `{readCount, pointsAmount:"5.00000", xpAmount:10}` — once per post per user, then `409 COMMUNITY_ALREADY_READ` |

Measured 2026-12-02: 39 posts total, 35 unread on a 30-minute-old account.
Draining all of them = +175 MQP and +350 XP, permanently one-shot.

## Notices

| Method | Path | Returns |
|---|---|---|
| GET | `/notices` | `{pinned:[...], items:[...]}` |
| POST | `/notices/{noticeId}/read` | 204 |

## Endpoints that do NOT exist (checked, so you stop looking)

`/attendance` (only `/check-in`), `/community/posts/{id}/like`, `/reaction`,
`/bookmark`, `/comments`, `/notifications/{id}/read`, `/me`, `/points`, `/wallet`,
`/mqp`, `/leaderboards`, `/invites/me`, `/referrals` — all 404. Rewards for
"read a post & like" are paid by the `/read` call alone; there is no separate
like action.

Admin surface lives on a different host (`https://qloungemqxmoon.qlounge.io`,
served by an ALB) and needs an admin session — not part of this bot.

## Reward table (from the project's own landing page)

| Action | MQP | XP |
|---|---|---|
| Sign up | 100 | — |
| Verify email | 20 | 5 |
| Set nickname & badge | 30 | 5 |
| Daily check-in | 20 | 2 |
| Check-in bonus (streak) | 100 | — |
| Read a post & like | 5 | 10 |
| A friend joins | 100 | — |

Sign-up and invite bonuses land in `locked` and unlock 7 days after registration.

## Notes for anyone extending this

- The `Origin` header is not enforced: the API answered identically with and
  without it. Sending `Origin: https://qlounge.io` and a browser UA is harmless
  and matches what the app does.
- The landing site has no login route at all. There is no web wallet to automate;
  the app is the only client, and it talks to exactly the endpoints above.
- Points are not transferable and have no market until the project opens the
  MQP → MQX swap (announced as "on the way", no date as of 2026-12-02).
