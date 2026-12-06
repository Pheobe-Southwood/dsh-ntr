# Composer visual report

Screenshots: 141

## Issue #42 narrow composer (320 / 360)

| width | side | send inside card | hittable | overlaps trigger |
| ---: | :--- | :--- | :--- | :--- |
| 320 | before | false | false | false |
| 320 | after | true | true | false |
| 360 | before | false | false | false |
| 360 | after | true | true | false |

PASS: the after composer keeps the send button visible and hittable.

## Phone footer rows

| shot | permission/model on the send line | tops (send / model / permission / trailing) |
| :--- | :--- | :--- |
| after/claude/closed-light-360 | true | 578 / 583 / 583 / 580 |
| after/codex/closed-light-360 | true | 578 / 583 / 583 / 580 |
| after/gemini/closed-light-360 | true | 578 / 583 / 583 / 580 |
| after/codebuddy/closed-light-360 | true | 578 / 583 / 583 / 580 |
| after/pi/closed-light-360 | true | 578 / 583 / 597 / 580 |
| after/agy/closed-light-360 | true | 578 / 583 / 583 / 580 |
| after/long/closed-light-360 | true | 578 / 583 / 583 / 580 |
| after/locked/closed-light-360 | true | 578 / 583 / 583 / 580 |
| after/empty/closed-light-360 | true | 578 / 583 / 597 / 580 |
| after/unloaded/closed-light-360 | true | 578 / 597 / 597 / 580 |

PASS: every phone composer keeps one footer row.