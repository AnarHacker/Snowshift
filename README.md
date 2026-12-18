# Snowshift

## Ulaanbaatar evacuation map

[Open the bilingual map](https://anarhacker.github.io/Snowshift/map/#en) or [run the fictional drill](https://anarhacker.github.io/Snowshift/).

The [Sükhbaatar district report, PDF page 56](https://back.sbd.gov.mn/storage/uploads/process/202304/file_1682068111480100_166376386542621.pdf#page=56) identifies gymnasiums at Schools 6 and 31 and Mongolian–Russian Joint School 3. [JICA's EMDC example, Fig. 2.2.1](https://openjicareport.jica.go.jp/pdf/12385092.pdf#page=35) lists historical planning capacity of 133 people each. No current activation, winter use, accessibility or vacancies have been verified. The map labels spaces unknown. Its three campus points are approximate OpenStreetMap locations, not confirmed entrances. Map tiles require a connection.

For overnight assistance, the separate [municipal service](https://nhtt.ub.gov.mn/?page_id=1375) link is a contact, not a guaranteed placement. Sources checked December 18, 2026. No drill or user input changes public data. OpenAI Codex generated the map integration and text. Leaflet 1.9.4 (map/LICENSE) and © OpenStreetMap contributors, https://www.openstreetmap.org/copyright.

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
