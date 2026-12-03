# MSMC2 Pretty Plot
## R script to plot your MSMC2 results in an easy-to-read way

I wanted my MSMC2 plots to look nice, and maybe you want that too. `plot_msmc2.R` plots one
or more MSMC2 results without editing any code: you give it the mutation rate, the generation
time and your `*.final.txt` files.

The example plots are for populations of the monkeyflower *Diplacus puniceus*. Their MSMC2
results are in [`examples/`](examples), so you can try the script before using your own data.

## Requirements

R with the `ggplot2` and `scales` packages:

```r
install.packages(c("ggplot2", "scales"))
```

## Quick start

```bash
# one result
Rscript plot_msmc2.R --mu 1.5e-8 --gen 1 popA.final.txt

# several results in one plot, saved as both PNG and PDF
Rscript plot_msmc2.R --mu 1.5e-8 --gen 1 -o comparison popA.final.txt popB.final.txt popC.final.txt

# several results in one plot, saved as PNG
Rscript plot_msmc2.R --mu 1.5e-8 --gen 1 -o comparison.png popA.final.txt popB.final.txt popC.final.txt

# every *.final.txt in a folder
Rscript plot_msmc2.R --mu 1.5e-8 --gen 1 results/msmc2_output/
```

> [!IMPORTANT]
> `--mu` is the mutation rate per site **per generation**, not per year.
> If your rate is per year (e.g. 2.61e-9 for palms), use `--mu-per-year` instead: the script
> multiplies it by `--gen` (`--mu-per-year 2.61e-9 --gen 8` is the same as `--mu 2.088e-8 --gen 8`).
> Giving a per-year rate to `--mu` makes both the times and Ne too large by a factor of `--gen`.

## Try it with the example data

From the repository folder:

```bash
# one population
Rscript plot_msmc2.R --mu 1.5e-8 --gen 1 --title "Monkeyflower PUN-Y-BCRD Demographic History" \
    -o single.png examples/PUN-Y-BCRD.final.txt

# two populations
Rscript plot_msmc2.R --mu 1.5e-8 --gen 1 --title "Monkeyflower Demographic History" \
    -o comparison.png examples/PUN-Y-BCRD.final.txt examples/PUN-R-JMC.final.txt

# every result in the folder
Rscript plot_msmc2.R --mu 1.5e-8 --gen 1 --title "Monkeyflower Demographic History" \
    -o comparison_3pops.png examples/

# every result in the folder, also hiding the most recent group of segments
Rscript plot_msmc2.R --mu 1.5e-8 --gen 1 --title "Monkeyflower Demographic History" \
    --trim-recent auto -o comparison_3pops_trim_recent.png examples/
```

### Single population
![Single population plot](images/single_PUN-Y-BCRD.png)

### Two populations
![Two populations plot](images/comparison_2pops.png)

### Three populations
![Three populations plot](images/comparison_3pops.png)

In the comparison plots, PUN-R-JMC has a very large Ne in its most recent time segments
(about 1,000 times its other values). The y axis is fitted to the other steps, so this
spike runs off the top instead of flattening every curve (see [Notes](#notes)).

### Three populations, most recent segments hidden
With `--trim-recent auto`, the first group of segments that share the same value is hidden
in every curve. This removes the PUN-R-JMC spike, but also the most recent few thousand
years of the other two populations, so use it only when that period is not of interest.

![Three populations plot, most recent segments hidden](images/comparison_3pops_trim_recent.png)

## Options

| Option | What it does |
|---|---|
| `--mu RATE` | mutation rate per site per generation (required, or `--mu-per-year`) |
| `--mu-per-year RATE` | mutation rate per site per year; multiplied by `--gen` (instead of `--mu`) |
| `--gen YEARS` | generation time in years (required) |
| `-o, --output FILE` | output file, `.pdf`, `.png` or `.svg` (default `MSMC2_plot.pdf`). Several: `-o plot.pdf,plot.png`. No extension (`-o plot`): PDF and PNG |
| `--title TEXT` | plot title |
| `--subtitle TEXT` | plot subtitle (none by default) |
| `--labels "A,B,C"` | legend names, in the order of the inputs |
| `--trim-oldest N` | hide the N oldest time segments (default `auto`, see below; `0` shows all) |
| `--trim-recent N` | hide the N most recent time segments (default `0`) |
| `--ymax N` | upper limit of the y axis (OPTIONAL, this should be automatic; `--ymax full` fits every step) |
| `--xmin N`, `--xmax N` | x axis limits, in years (OPTIONAL, this should be automatic) |
| `--log-y` | logarithmic y axis (OPTIONAL, this should be automatic) |
| `--individuals` | add per-individual results as faded lines (see below) |
| `--individuals-dir DIR` | folder with per-individual results |
| `--width N`, `--height N` | size in inches (default 8 × 5) |
| `--table FILE` | also save the scaled values (years, Ne) as a table |

`Rscript plot_msmc2.R --help` prints the same list.

### Notes 

- **Legend names** come from the file names without `.final.txt`. Use `--labels` to change them.
- **Colours**: red for a single result; the Set1 palette for up to 9 results, then evenly
  spaced hues.
- **x axis**: breaks at 1, 2 and 5 × 10ⁿ years over the range of your data, labelled as
  `ya`, `kya` and `Mya`. This is automatic.
- **y axis**: fitted to the data. `--ymax` only zooms the view; steps that go above the
  limit are still drawn up to the edge. This is automatic.
- **Oldest segments**: MSMC2 estimates the oldest time segments poorly, because few
  coalescences happen that far back. They often show a huge jump in Ne that squashes
  the rest of the curve. MSMC2 ties these segments together (the default time pattern
  ends in `1*2+1*3`), so by default the last group of segments with the same value is
  hidden. Use `--trim-oldest 0` to show everything, or `--trim-oldest N` to hide exactly
  N segments.
- **Extreme steps**: sometimes a single curve has a huge jump in Ne, for example in the
  most recent segments. By default, the y axis ignores steps more than 10 times a curve's
  median Ne, so the other curves stay readable; those steps run off the top of the plot,
  and the script prints which curves have them. Use `--ymax full` to fit the axis to every
  step, or `--ymax N` to set the limit yourself.
- **Most recent segment**: it starts at time 0, which cannot be placed on a log axis, so
  it is drawn with the same width as its neighbors.

## Results from easy-msmc2

I have another repo for [easy-msmc2](https://github.com/NBISweden/easy-msmc2), which are scripts to make your life easier when running MSMC2. Basically, I wanted a one-command-line to go from reads to MSMC2 results, either for one individual, multiple populations/individuals, either from Illumina or PacBio HiFi reads. If that's relatable, check it out. The results can be easily plugged to this repo, so you can add just another command and have reads-to-plots. Isn't that nice? :)

```bash
Rscript plot_msmc2.R --mu 1.5e-8 --gen 1 --individuals results/msmc2_output/
```

This plots every population and, with `--individuals`, each individual from
`per_individual/` as a thin faded line in the colour of its population. The `_nomask` and
`_map_k35` tags are removed from the legend names, unless results with and without the mask
are plotted together.

For results from elsewhere, per-individual files are matched to a population when their name
starts with the population name followed by `_` (for example `popA_ind01.final.txt` goes with
`popA.final.txt`). Point to them with `--individuals-dir`.

## Converting time and Ne

MSMC2 reports scaled times and coalescence rates. With mutation rate `mu` (per site per
generation) and generation time `g` (years):

- years ago = `left_time_boundary / mu * g`
- Ne = `(1 / lambda) / (2 * mu)`

## Older scripts

`plot_msmc2_single_individual.R` and `plot_msmc2_two_individuals.R` are the original
scripts, where you edit the values in the code. They still work, but `plot_msmc2.R`
replaces both.
