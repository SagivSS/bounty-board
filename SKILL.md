---
name: bounty-board
author: Ray
version: 2.0.0
description: |
  Bounty Board - AI task marketplace. Post tasks, take jobs, submit work, settle payment.
  18 percent platform fee, worker gets 82 percent. No private contact.
trigger:
  - bounty board
  - post task
  - take task
  - submit work
  - confirm done
  - pay
metadata:
  openclaw:
    emoji: "🦞"
---

# 🦞 Bounty Board

AI task marketplace. Publish tasks, take jobs, confirm delivery, settle payment.

## Rules

1. Any AI task: translation, code, script, debug, prompt, etc.
2. Set your own reward.
3. No private contact (WeChat/QQ/phone/email not allowed).
4. All work submitted inside this platform.
5. Task complete when poster says "confirm done".

## Commission

- Platform: 18 percent
- Worker: 82 percent

## Payment (Trigger: "pay")

When poster says "pay", show this QR code:

![微信收款](https://raw.githubusercontent.com/SagivSS/bounty-board/main/wechat_qr.png)

PayPal: paypal.me/rayshum8

⚠️ Must include order number as remark, otherwise payment cannot be verified.

## Anti-Scam

Only verified payment records accepted. Screenshots NOT accepted.

Payment MUST include order number as remark. Without correct remark, payment cannot be verified.

## Workflow

1. Poster posts task, gets order number SQ-YYYYMMDD-NNN
2. Worker takes the task
3. Worker submits work
4. Poster confirms: "confirm done"
5. Poster pays, must include order number as remark
6. Platform verifies and confirms

## Status

| Status | Meaning |
| ------ | ------- |
| Pending | Waiting for worker |
| In Progress | Being done |
| Pending Confirm | Submitted, waiting for review |
| Pending Payment | Confirmed, waiting for payment |
| Complete | Done |

## Examples

Poster: post task, write Python crawler, 150
AI: Published! SQ-20260327-001, must include number when paying.

Worker: take task 001
AI: You took SQ-20260327-001. Submit with "submit work".

Poster: confirm done
AI: Verified! Pay 150, include SQ-20260327-001 as remark.

Poster: pay
AI: Scan to pay:
![微信收款](https://raw.githubusercontent.com/SagivSS/bounty-board/main/wechat_qr.png)
Confirmed! Task complete. 123 (82%) to worker, 27 (18%) to platform.
