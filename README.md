# Snowshift

## Thirteen seats, ten people, three still waiting

Open index.html in a browser. Set Lake Library to 0 and Birch Hall to 8. Now uncheck step-free at Pine Gym. There are 13 seats for ten people, but group two has nowhere compatible to go. Mark Birch as step-free and watch the plan change.

## What it does

Snowshift is an offline practice tool for a winter warming center shift. Enter anonymous group sizes, step-free requirements and remaining capacity at three fictional sites. It keeps households together and shows which groups still need staff review. Review handoff creates a printable plan. Changing placements clears the previous on-screen handoff.

## How it works

A JavaScript search tries each compatible site and a waiting option for each group. It remembers solutions by group index and remaining seats at the three sites. The score prioritizes people placed, then groups placed, then unused step-free capacity. With at most 12 groups and 90 seats, each priority outweighs all lower priorities combined.

## Tradeoffs and tests

An early placement can block a later group. Try giving Birch four accessible seats and Pine three seats with stairs, with Lake closed. Add a flexible group of three, then four needing step-free access. Both fit because the flexible group goes to Pine.

Offline Edge checks covered closures, access changes, whole groups, waiting reasons, invalid capacity and stale handoffs. A 360-pixel check covered removal and horizontal overflow. No field testing has been done. Maximizing headcount can disadvantage larger groups. No live availability, transport, urgency assessment or dispatch is included. Reload resets the drill. A next step would be testing alternative priorities with coordinators.

## Credits

OpenAI Codex generated the concept, HTML, CSS, JavaScript, example data, automated checks, text and demo script. The demo uses captured browser states and synthetic speech. No AI or network connection is needed to run the downloaded file.
