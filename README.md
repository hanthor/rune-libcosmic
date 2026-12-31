# rune-libcosmic

COSMIC for Rune: part of the toolkits for the [Rune](https://github.com/anomalyco/rune) UI framework.

Apps that look like libcosmic draws them. COSMIC's fonts, Open Sans and Noto Sans Mono, are in
`fonts` with their licences.

## An app

```rust
use rune_libcosmic::prelude::*;

struct Hello { times: u32 }

impl App for Hello {
    fn view(&self, b: &mut Build<'_, Self>) -> El {
        let header = header_bar(b, vec![], vec![]);
        let press = Button::suggested("hello", "Hello")
            .on_press(|app: &mut Self, _| app.times += 1)
            .build(b);
        window(b, header, col().padding(24.0).child(press))
    }
}
```

`cargo run --example libcosmic-gallery` shows the widgets.

## Use it

Rune has no releases yet, so this isn't on crates.io. Depend on it by git revision, and take the same
Rune revision as `Cargo.toml` here. It needs Rust 1.99.

## The other toolkits

| Desktop | Toolkit |
|---|---|
| GNOME | [rune-adwaita](https://github.com/hanthor/rune-adwaita) |
| KDE Plasma | [rune-plasma](https://github.com/hanthor/rune-plasma) |
| COSMIC | this one |
| Niri | [rune-dux](https://github.com/hanthor/rune-dux) |
| Xfce | [rune-xfce](https://github.com/hanthor/rune-xfce) |
| Pantheon | [rune-pantheon](https://github.com/hanthor/rune-pantheon) |
| Shared by all | [rune-desktop](https://github.com/hanthor/rune-desktop) |

This was `crates/rune-libcosmic` in rune-adwaita, and its history came along.
