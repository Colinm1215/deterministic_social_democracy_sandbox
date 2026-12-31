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
- Before many events of the main game the KPD decides first, in the scenes `k_b_...` (see `BEFORE` in `k_dispatch`). An option can set `k_f_<event>` to steer the SPD's choice, or `k_skip_<event>` to settle the event itself.
- `k_c_...` are government cards adapted from the SPD's cards in `source/scenes/government_affairs/`.
- `k_main` also shows the monthly news of `main`, with "we" changed to "the Social Democrats".
