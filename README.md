# rbchords: 'Real Book'-style chord charts in LaTeX

Chord-only lead sheets with Real Book style chord symbols. Chords are placed on a beat grid inside each bar. The layout is shared, and you choose between two looks:

| Package | Look | Fonts |
|---|---|---|
| `rbchords-lilyjazz` (Style A) | Bold, upright Real Book hand | LilyJAZZ Chord + LilyJAZZ Text |
| `rbchords-petaluma` (Style B) | Lighter, pencil-like hand | Petaluma Script + Petaluma (symbols) |

## Files

- `rbchords-core.sty` — the layout engine: bars, beat grid, rows, chord parsing. You don't load it directly.
- `rbchords-lilyjazz.sty` — Style A. Sets fonts and symbols, loads the core.
- `rbchords-petaluma.sty` — Style B. Sets fonts and symbols, loads the core.
- `chart-demo.tex` — an example chart.

To switch style, change only the `\usepackage` line. The chart itself stays the same.

## Requirements

- **XeLaTeX or LuaLaTeX** (the packages use `fontspec`; pdfLaTeX will not work).
- The fonts are included in the `fonts/` folder, each with its licence file, so nothing needs to be installed. Keep `fonts/` next to your chart: the style files load the fonts from there. Both fonts are free:
  - **LilyJAZZ** (Style A), from <https://github.com/OpenLilyPondFonts/lilyjazz>
  - **Petaluma** (Style B, SIL Open Font License), by Steinberg, from <https://github.com/steinbergmedia/petaluma>
- Put the three `.sty` files next to your chart, or in your local `texmf` tree.

## Usage

```latex
\documentclass[11pt]{article}
\usepackage[a4paper,margin=2cm]{geometry}
\pagestyle{empty}

\usepackage{rbchords-lilyjazz}     % Style A
% \usepackage{rbchords-petaluma}   % Style B

\begin{document}
\RBtitle[composer=A. Composer, style=Medium Swing, key=C]{Chart Demo}

\begin{chart}
\RBrow[A]{ |: D-7        | G7          | C^7      | C^7 }
\RBrow{    Eh7  A7b9    | D-7  G7     | C6   A7  | D-7 G7 :| }
\RBrow*[C]{ C^7 A-7 D-7 G7 | C6 . . G7#5 | % | C6 }
\end{chart}
\end{document}
```

Compile with `xelatex chart.tex` or `lualatex chart.tex`.

### Commands

- `\RBtitle[composer=…, style=…, key=…, original-key=…, subtitle=…]{Title}` — the header. The title is centred, a subtitle (if given) goes under it, the style in parentheses and the key go on the left, and the composer goes on the right. All fields are optional. `key=` and `original-key=` understand `#` and `b`, so `key=C#m, original-key=Eb` prints "Key: C♯m (orig. E♭)". With only `original-key=` it prints "Original key: E♭". The older form `\RBtitle{Title}[Style]` still works.
- `\begin{chart}[options] … \end{chart}` — the chart. Options apply to this chart only.
- `\RBrow{…}` — one line of bars.
- `\RBrow[A]{…}` — the same, with a section letter boxed in the left margin.
- `\RBrow*{…}` — ends the line with a final double bar.
- `\RBrow[A]<options>{…}` — options in angle brackets apply to this row only, e.g. `\RBrow<bars-per-line=6>{…}` or `\RBrow[A]<shrink=chord>{…}`. Any key from the options table works here.
- `\RBform[Then:]{A, B, A, C (ad lib)}` — a road-map line: each comma-separated item becomes a boxed section label; text in parentheses stays plain text after its box. Handy for calling sections that are already written out instead of writing them again.
- `\RBlabelbox{A}` — a single boxed section label, for use in your own text.
- `\RBchord{G7b9}` — a single chord symbol, for use in running text. Outside a `chart`, `#` and `^` are still special characters in LaTeX, so use `\RBchord` there only for chords without ♯ or Δ (or write it inside a `chart`).
- `\RBsetup{options}` — settings for the whole document.

### Bars and beats

- `|` separates bars. A `|` at the very start or end of a row is optional, so you can copy rows like `| A6 G#7(+5)/D |` as they are.
- Special bar lines:

  | Type | Prints |
  |---|---|
  | `\|\|` | double bar |
  | `\|:` | start repeat |
  | `:\|` | end repeat |
  | `:\|:` | end + start repeat |

  Write the `:` directly against its bar line. They work anywhere in a row, including at its start or end, e.g. `\RBrow{|: C | F :|}` or `\RBrow{… | % ||}`. `\RBrow*` ends the row with a final double bar unless the row already ends with a repeat or double bar.
- Chords in a bar are separated by spaces, and the bar's beats are divided evenly between them. In 4/4:
  - one chord → beat 1
  - two chords → beats 1 and 3
  - four chords → one per beat
- `.` is an empty beat: `C6 . . G7` puts G7 on beat 4.
- An empty bar is just spaces between two bar lines: `| Dmaj7(#11) |   :|` gives a bar of DΔ7(♯11) followed by an empty bar. (Bar lines with nothing at all between them, `||`, are a double bar.)
- If the number of slots doesn't divide the beats evenly (e.g. three chords in 4/4), you get an error asking you to pad the bar with `.`.
- A bar containing only `%` gets a bar-repeat sign.

### Chord syntax

`Root[accidental]suffix[/bass]`

| Type | Prints | Example |
|---|---|---|
| `b` | ♭ | `Bb^7`, `A7b9` |
| `#` | ♯ | `F#h7`, `Eb7#11` |
| `^` | Δ (major 7) | `C^7` |
| `h` | ø (half-diminished) | `Eh7` |
| `o` | ° (diminished) | `Ebo7` |
| `-` | − (minor) | `D-7` |
| `/X` | slash bass (only when `X` is a note name A–G) | `C^7/E`, `A/B` |
| `/` + anything else | stays in the suffix | `E6/9`, `C6/9/G` |

Anything else (`sus4`, `alt`, `13`, `+5`, `(`, `)`) is printed as typed.

### Symbol styles

You can write chords in everyday notation and let a symbol style translate the suffix (root and bass note are never touched):

| Style | `maj` | `min` | `m` | `dim` | Example: `C#m7  Amaj7  Bdim7` |
|---|---|---|---|---|---|
| `as-typed` (default) | maj | min | m | dim | C♯m7  Amaj7  Bdim7 |
| `realbook` | Δ | − | − | ° | C♯−7  AΔ7  B°7 |
| `mybook` | Δ | m | m | ° | C♯m7  AΔ7  B°7 |

Choose one per chart (`\begin{chart}[symbols=mybook]`) or for the whole document (`\RBsetup{symbols=mybook}`).

**Defining your own.** A style is an ordered list of `{find}{replace}` pairs, defined in the preamble:

```latex
\RBnewsymbols{mystyle}{ {maj}{^} {min}{m} {dim}{o} }
```

The replacement may use the shorthand characters (`^` Δ, `-` −, `o` °, `h` ø, `b` ♭, `#` ♯) or plain text. The pairs are applied one after another, so later pairs also see the result of earlier ones. Put longer patterns first: replace `maj` and `dim` before `m`, or `m`→`mi` will also turn `dim` into `dimi`. Defining a style with an existing name (e.g. `mybook`) replaces it.


### Options

| Key | Default | Meaning |
|---|---|---|
| `beats` | `4` | Beats per bar, e.g. `beats=3` for a waltz |
| `bars-per-line` | `4` | Bars per row; bar width is fixed from this, so short rows don't stretch |
| `grid` | `true` | Show faint beat ticks under each bar |
| `grid-color` | `black!30` | Colour of the beat ticks |
| `row-height` | `0.95cm` | Height of the bar lines above the baseline |
| `row-depth` | `0.35cm` | Depth of the bar lines below the baseline |
| `row-sep` | `4pt` | Space between rows |
| `padding` | `5pt` | Space between a bar line and the first chord |
| `barline` | `0.7pt` | Bar line thickness |
| `min-scale` | `0.6` | Smallest a chord may be scaled to fit; `min-scale=1` never shrinks |
| `six-nine` | `inline` | `inline` prints 6/9 on one line; `diagonal` raises the 6 and lowers the 9 around the slash, like a fraction (Real Book style) |
| `shrink` | `bar` | `bar`: all chords in a crowded bar are scaled by the same amount, so the bar keeps one size; `chord`: each chord is scaled on its own |
| `symbols` | `as-typed` | How chord suffixes are translated: `as-typed`, `realbook`, `mybook`, or a style of your own (see *Symbol styles*) |

Options can be set at three levels, each overriding the one before:

- whole document: `\RBsetup{shrink=chord}` in the preamble
- one chart: `\begin{chart}[beats=3, grid=false] … \end{chart}`
- one row: `\RBrow<bars-per-line=6>{…}`

## Things to know

- **The beat grid only shows where the beats are.** The ticks don't affect where chords go. Hide them with `grid=false`.
- **How wide chords are fitted.** A chord may use its own beat slot, any empty `.` slots after it, and, if it is the last chord in the bar, the bar's right padding. Only if it is still too wide is it scaled down, never below `min-scale`. With `shrink=bar` (the default) every chord in that bar is scaled by the same amount, so a run like `Esus4 E D#sus4 D#` keeps a single size; with `shrink=chord` only the chords that don't fit are scaled. Beyond that it runs into the next slot. So `C6 . . G7` gives C6 three beats of room, while a chord on beat 4 or in a four-chord bar may still come out smaller (cramped Real Book bars look like that too).
- **Repeat bars are slightly narrower inside.** A bar that starts with a repeat sign has less room for chords, so its beats sit a little to the right of the bars above and below.
- **Inside `chart`, `#`, `^` and `%` are plain characters.** That lets you type `F#h7`, `C^7` and `%` directly, but it also means `%` can't start a LaTeX comment inside a chart: a "comment" line there is printed on the page. Put comments outside the environment.
- **Chart content can't go inside a `\newcommand`.** A `#` in a macro definition is a LaTeX error, so write rows containing ♯ chords directly inside the `chart` environment.
- **LilyJAZZ's symbols are on ASCII keys.** The LilyJAZZ Chord font keeps its symbols on ordinary keys (`>` ♭, `<` ♯, `@` ø, `^` Δ). The package handles this, so you never type those keys yourself.
- **The LilyJAZZ text font has a very round lowercase d.** In titles, "Chord" can look like "Choro". The chord font itself reads clearly.
- **Styling hooks.** To change the look, redefine the hooks after loading a style: `\RBrootfont`, `\RBsuffixfont`, `\RBsuffixraise`, `\RBsixninefont`, `\RBtextfont`, `\RBlabelfont`, `\RBformfont`, `\RBflat`, `\RBsharp`, `\RBmaj`, `\RBhalfdim`, `\RBdim`, `\RBminus`, `\RBslash`, `\RBrepeat`.
- **Compatibility.** Tested with TeX Live 2023 (LaTeX kernel 2023-11-01, expl3 2024-01-22) and XeLaTeX, and with TeX Live 2026 and LuaLaTeX.

## Not (yet) supported

- First and second endings (volta brackets)
- Road-map signs: segno, coda, D.S. al Coda, D.C., Fine
