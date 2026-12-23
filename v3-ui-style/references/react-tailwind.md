# The v3 style in React and Tailwind

How to carry the design into React, Tailwind CSS 4 and shadcn/ui (Radix). Read it with the principles file when the project uses that stack; the rules and values stay those of the principles and area files, this file only says where they go.

The example is [n8n-ops](https://github.com/ShlomiPorush/n8n-ops) at `ffbce7a0` (React 19, Tailwind CSS 4, shadcn/ui on Radix, TanStack Query, React Router; MIT). Paths below are under its `apps/web/`. Open them there when a line here is not enough; no n8n-ops code is bundled.

## Read n8n-ops with care

- It has two designs in one app. Only **Compact** is the v3 style: the values on `:root` and `.dark` in `src/index.css`, and classes without a prefix or with `compact:`. **Regular**, its default, is another design: skip `html[data-design="regular"]`, every `regular:` class and `src/components/skin/`. A project with one design needs neither the variants nor `src/lib/design.ts`.
- Its Compact look last followed v3 in October 2026. Where it differs from the principles file, the principles file is right. Behind today: a coloured bar on alert rows and action buttons in the bell, a spinner without the 300ms delay, a tablet rail without names, a page that is not raised and status text on tints at its own mix (75% and 85%).
- On purpose in that product, not part of the style: breadcrumbs in the top bar beside the title (v3 keeps them at the head of the page, NL-6), English only and left to right only, Title Case headings.

## Tokens

- One CSS file holds everything, in three layers: the `--ui-*` tokens of the principles file on `:root` and `.dark`; the names shadcn expects as aliases of them (`--background: var(--ui-bg)`, `--card: var(--ui-panel)`, `--popover: var(--ui-raise)`, `--primary: var(--ui-accent)`, `--muted-foreground: var(--ui-muted)`, `--border: var(--ui-line)`, `--destructive: var(--ui-fail)`, `--ring: var(--ui-focus)`); and `@theme inline`, which turns both into utilities. A component added later from shadcn then arrives in the right colours.
- Empty Tailwind's own scales first, so a class outside the design does not exist: `--color-*: initial`, `--text-*: initial`, `--radius-*: initial`, `--shadow-*: initial`, `--font-weight-*: initial`, `--tracking-*: initial`, `--breakpoint-*: initial`. Then define the type scale as named sizes with their line height, letter spacing and weight (`text-h1`, `text-figure`, `text-title`, `text-h2`, `text-head`, `text-body`, `text-ctl`, `text-small`, `text-meta`), the radii, the three shadows, the control heights as spacing (`h-ctl` 34px, `h-ctl-sm` 28px, `h-chip` 30px) and the breakpoints 761, 1101 and 1280px.
- shadcn's `--accent` is its hover tint, not the v3 accent: map it to a 6% tint of the ink. The v3 accent is `--primary`.
- Teach the class merger behind `cn()` the named sizes, weights, radii and shadows, or it can take `text-ctl` for a colour and drop one of two classes (`src/lib/utils.ts`).
- Tone classes for tags and banners are utilities (`@utility tint-ok`) that set the tinted background and the `--ui-*-text` colour together, so no component mixes its own.
- Tailwind CSS 4 already puts `hover:` behind `(hover: hover)` (MO-4). Keep it that way, and gate hover rules you write in CSS yourself.

## Components

Keep the shadcn files as the project's own components and shape them once; pages use them and add no colours, sizes or shadows.

| v3 | In React |
|---|---|
| `uiDialog` and the phone sheet (DS-1 to DS-4, DS-24) | One `DialogContent` with grip, X, scrolling body and foot. The sheet is the same component below 761px by CSS, with the drag, pull and growing height in one function on the panel element. Radix gives the focus trap and Escape, and returns the focus to a `Dialog.Trigger`; a dialog opened from code has none, so return it in `onCloseAutoFocus` (AX-6). `src/components/ui/dialog.tsx` |
| Back closes the top layer (DS-10) | One stack of open layers that adds and removes history entries, used by every layer through a hook. The entry is added a tick after opening, or Strict Mode's double mount leaves one behind; leaving to another page from a layer replaces the entry. `src/lib/overlay-history.ts` |
| `showConfirmModal` (DS-12) | A provider with `useConfirm()` that returns a promise; a second question answers the first with no. `src/components/confirm.tsx` |
| `showToast` (FB-2) | A small store and one `Toaster`, one toast at a time, that waits under the pointer and the focus. `src/lib/toast.ts` |
| Save bar and unsaved changes (SV-1) | A provider in the shell; each form registers its count, save, discard and check, and the router's blocker asks once for all of them. `src/components/save-bar.tsx` |
| `uiOnce` (FB-20) | Two parts. A `BusyButton` that takes a promise shows the state (`src/components/kit.tsx`), but it guards only itself: a second button or Enter in the form still sends. Hold the action by its key as well, once for all its callers: `useIsMutating` with a `mutationKey` that names the object disables them, and the submit function returns when `queryClient.isMutating` finds that key running. |
| Panel, alert row, KPI, empty, failed, locked, loading, copy, user text | One file of page parts. `src/components/kit.tsx` |
| Page refresh (SV-10, SV-13) | The query client: refetch by interval or on a server event, never while hidden: an interval stops by itself, an event must invalidate with `refetchType: "none"` while the tab is hidden, for every topic (n8n-ops does so for one only), and the focus refetch catches up. Its structural sharing gives "draw only a change"; keep the old rows while a new filter loads, and tell a first failure from a failed refresh. `src/lib/live.ts`, `src/lib/load-state.ts` |
| Page state in the address (NL-3) | Search parameters of the router are the state, not a copy in `useState`. |
| Timings | One file of named constants, taken from the area files. `src/lib/behavior.ts` |

A portal moves only the DOM: React events still bubble to the component that opened the layer, so a click in a dialog reaches the handler of the row that holds it. A toast must stay usable beside an open dialog: a click on it does not count as a click outside, and it is not made inert.

## Guards

A unit test that reads the sources (`src/design.test.ts`) and fails on: a raw hex colour, a Tailwind palette colour (`bg-red-500`), a Tailwind text size (`text-sm`), an arbitrary font size, radius or shadow (`rounded-[7px]`), a date formatted outside the shared helpers (FW-9), and an asset from another server. Add the two v3 guards in the same way (`v3-code/README.md`): a layer built outside the shared builders (a Radix `Content` or a `createPortal` in any other file, with a list of exceptions and their reasons), and a route without a refresh or a listed reason. Accessibility scans of every page and end-to-end checks of the layout run in CI.

## Right to left

n8n-ops does not support it, so do not copy its direction handling. In a project with Hebrew, follow shadcn's [RTL guide](https://ui.shadcn.com/docs/rtl): `"rtl": true` in `components.json` makes its command write logical classes into components you add, only for its newer styles; `shadcn migrate rtl` converts components that are already there; its direction provider tells the Radix parts which way to open. In your own code use only logical utilities (`ps-`, `me-`, `start-`, `text-start`). Then look by hand at what may not flip: slide-in animations inside portals (they need `dir` on the content), `translate-x`, chevrons, and the switch knob (RT-1), and align fields with an LTR value (RT-6). This part comes from the libraries' documentation, not from either product.
