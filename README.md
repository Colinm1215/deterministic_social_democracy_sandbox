# Social Democracy: An Alternate History

## Included Libraries

[jquery v1.11.1](https://releases.jquery.com/)

[d3.js v7](https://d3js.org)

[d3-parliament](https://github.com/geoffreybr/d3-parliament)

## Building the game

1. Install [dendrynexus](https://github.com/aucchen/dendrynexus)

2. Run `dendrynexus make-html` in this folder.

To update dendrynexus in `package-lock.json`, run `npm install --upgrade https://github.com/aucchen/dendrynexus`

## Playable KPD campaign

Choose "Play as the KPD" on the start page. The scenes are in `source/scenes/kpd/` and all have the prefix `k_`.

- `k_start` sets up the campaign (`play_kpd = 1`), `k_main` is the hand, `k_status` is the sidebar.
- `k_dispatch` runs after `post_event` on every turn. It lets the computer play the SPD through all events of the main game (see `POLICY` for its preferences) and shows them as newspaper reports, then updates the KPD's own numbers.
- Cards use the tags `k_party`, `k_para`, `k_govt`, `k_sov` and `k_def`; events use `kevent`. A card named `k_x` automatically has a timer `k_x_timer`.
- The systems of Red Guards and revolution are adapted from [Biennio Rosso](https://github.com/Colinm1215/biennio_rosso_sandbox).
