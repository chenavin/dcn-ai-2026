# Communication Networks for Data Centers and AI

Course materials for Communication Networks for Data Centers and AI (Ben-Gurion University, course 361-2-2460, semester A 2026–27), taught by Chen Avin.

The pages are made by Claude (Anthropic); their content is reviewed and approved by Chen Avin.

The site is served with GitHub Pages from the `main` branch at https://chenavin.github.io/dcn-ai-2026/.

## Units

| Unit | Topic | Home session | Class demos | Class slides | Exam questions |
|------|-------|--------------|-------------|--------------|----------------|
| 8 | Collectives | [units/08-collectives/](https://chenavin.github.io/dcn-ai-2026/units/08-collectives/) | [#class](https://chenavin.github.io/dcn-ai-2026/units/08-collectives/#class) | [slides/](https://chenavin.github.io/dcn-ai-2026/units/08-collectives/slides/) | [exam/](https://chenavin.github.io/dcn-ai-2026/units/08-collectives/exam/) |

Other demo: [Valiant Load Balancing](https://chenavin.github.io/netdemos/vlb/) (in the netdemos repository).

## Layout

```
index.html                 course home page
units/NN-name/index.html   a unit's home session (one self-contained HTML page)
units/NN-name/slides/      the unit's class slides (a web page, arrow keys or click to step), when published
units/NN-name/exam/        sample exam questions for the unit (multiple choice with an explanation line), when published
```

Each page runs in the browser with nothing to install. Progress is saved in the browser's local storage only.

## Adding a unit

Add a folder `units/NN-name/` with an `index.html`, then add a card to the root `index.html` and a row to the table above.
