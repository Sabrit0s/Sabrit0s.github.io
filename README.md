# Sabrit0s

Personal site of Ahmed Sabry: attacks, labs and tools from a home hacking lab.

**Live:** https://sabrit0s.github.io/

![Preview](preview.jpg)

## What is inside

- A portrait with a second self: the photo redrawn in live characters. It opens the page, burns away, and returns under the pointer.
- Six attack walkthroughs, each with how it is caught and how to stop it. `LAB` means it was run in my own lab, `SIM` means it is a simulation.
- A small terminal you can type in. Start with `help`.
- Lab projects, case files and courses.
- English and Arabic, with a switch in the header.
- A motion switch, and support for the system "reduce motion" setting.

## How it is built

One static page with no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

| File | What it is |
| --- | --- |
| `index.html` | The whole site: markup, styles and script |
| `ahmed.webp` | Portrait |
| `leakhunter.webp` | LeakHunter prototype dashboard, synthetic data only |
| `preview.jpg` | Image shown when the link is shared |

The particle field is plain WebGL. Scroll motion uses [GSAP](https://gsap.com) with ScrollTrigger, and [Lenis](https://lenis.darkroom.engineering) for smooth scrolling.

All attack output on the page is reconstructed, uses documentation-only addresses and never touches a real system.
