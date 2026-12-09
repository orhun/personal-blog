+++
title = "Eyes closed, terminal awake."
date = 2026-12-09

[taxonomies]
categories = ["Projects"]
+++

Making terminal applications more accessible to humans and agents.

<!-- more -->

<img class="glowing-border" src="/introducing-molerat/terminal-awake.png" width="80%"/>

Recently I've covered how to debug Rust programs in big 2026<a href="https://blog.jetbrains.com/rust/2026/11/10/debugging-rust/" target="_blank" rel="noopener noreferrer">\*</a>.  
Some of the immediate responses were in the lines of:

<q>"<i>You don't debug, Claude does it</i> 😂"</q>

That's fair, but doing so would take away the visual experience of debugging. I still find it useful to watch the program's state change as I step through it.

Luckily, it's possible to combine both approaches now: let the agent operate the debugger, while you watch it in real-time:

<video controls muted width="100%">
  <source src="/introducing-molerat/rustrover-mcp-debugger.mp4" type="video/mp4">
</video>

<center><sup>
RustRover's MCP-powered debugger running automagically
</sup></center>

<q>So you just say "debug this" and it controls the debugger for you? That's pretty neat!</q>

Yep, but you know what would be even cooler? <g>Doing the same thing in the terminal</g>.

And no, I'm not talking about asking the agent to debug things and just give us an output.  
I want the agent to operate the TUI (such as <a href="https://github.com/godzie44/BugStalker" target="_blank" rel="noopener noreferrer">BugStalker</a>) and let us watch it real-time.

That's the challenge we're taking on.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 25rem), 1fr)); align-items: center; gap: 1rem; width: 100%; margin: 1.5rem 0;">
  <div style="min-width: 0; padding: 0.75rem 1rem; border: 1px solid currentColor; border-radius: 8px; color: #fff;">
    <p>The agents can use <span style="color: #e9d5ff; text-shadow: 0 0 5px #c084fc, 0 0 12px #a855f7;">CLIs</span> really well.</p>
    <p>But the output is usually <i>not visible</i>.</p>
    <p><span style="color: #e9d5ff; text-shadow: 0 0 5px #c084fc, 0 0 12px #a855f7;">TUIs</span> are more visually friendly than CLIs.</p>
    <p>But the agents <i>can't use</i> them effectively.</p>
  </div>
  <div role="img" aria-label="A human watches and can intervene while an agent operates the TUI in a shared live session, with handoff between them." style="min-width: 0; display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.5rem; text-align: center;">
    <div style="grid-column: 1 / -1; font-weight: bold;">shared live session</div>
    <div style="grid-column: 1 / -1; line-height: 1;">↙　↘</div>
    <div style="min-width: 0; padding: 0.5rem; border: 1px solid currentColor; border-radius: 8px;">human watches<br>&amp; intervenes</div>
    <div style="min-width: 0; padding: 0.5rem; border: 1px solid currentColor; border-radius: 8px;">agent operates<br>the TUI</div>
    <div style="grid-column: 1 / -1;">↖ <strong>handoff</strong> ↗</div>
  </div>
</div>

Let's start experimenting to achieve this!

<img src="/introducing-molerat/lethimcook.gif" style="width: 25%"/>

---

## **Making the terminal cells & input visible to the agent**

The terminal consists of a grid of cells like this:

<pre style="display: table; width: fit-content; max-width: 100%; box-sizing: border-box; margin: 0.5rem 0; padding: 0.5rem 1rem;">
<code style="display: block; margin: 0;">╔═══╦═══╦═══╦═══╦═══╦═══╦═══╗
║ r ║ a ║ t ║ a ║ t ║ u ║ i ║
╠═══╬═══╬═══╬═══╬═══╬═══╬═══╣
║ i ║ s ║   ║ a ║ w ║ s ║ m ║
╚═══╩═══╩═══╩═══╩═══╩═══╩═══╝</code></pre>

Each one contains a character and some attributes, such as color and style.

<q>How about we give all those cells to the agent and let it figure out what to do?</q>

Yessir. In simpler words, we'll give the "screenshot" of the whole terminal to the agent.

> I maintain the <a href="https://github.com/orhun/ratty" target="_blank" rel="noopener noreferrer">Ratty</a> project, which is an experimental terminal emulator that will be our playground. 🧀

So I went ahead and implemented the MCP-powered <a href="https://github.com/orhun/ratty#agent-control" target="_blank" rel="noopener noreferrer">agent control feature</a> to Ratty.  
As of today, it provides these three crucial functions to the agents:

- `observe`: read visible terminal content, styles, cursor and input modes
- `type_text`/`press`: send text and key presses
- `set_shape`: choose a shape for the terminal

<video controls muted width="100%">
  <source src="/introducing-molerat/ratty-mcp-demo.mp4" type="video/mp4">
</video>

<center><sup>
The agent is able to read the terminal content real-time and type in commands while we are watching.
</sup></center>

<q>So, success?</q>

Unfortunately no. There is a big problem...

1. Terminal cells show the UI's "appearance", but not its "meaning".
2. They don't tell an agent what is going on or what actions are available.
3. So the agent has to <i>guess</i>.

As for a simple example, consider this TUI:

<pre style="display: table; width: fit-content; max-width: 100%; box-sizing: border-box; margin: 0.5rem 0; padding: 0.5rem 1rem;">
<code style="display: block; margin: 0;">┌──────── Ratatui recipe ───────┐
│ > Chop the vegetables         │
│   Add the Ratatui             │
│   Cook until render           │
└───────────────────────────────┘</code></pre>

Agent be like: <i>"I see three tasks. Is `>` a selection, a cursor or a tiny spaceship?"</i>

So, we need a better approach.

---

## **Adding semantic information to the terminal**

Basically, we need to understand the terminal without "seeing it".  
This is actually the same problem that <g>screen-reader users</g> face!

<q>How do we solve this accessibility problem in the terminal nowadays? Maybe that could give us a direction.</q>

Uh... that's a bit complicated. See this <a href="https://github.com/ratatui/ratatui/discussions/2190" target="_blank" rel="noopener noreferrer">Ratatui discussion about accessibility</a>, which points to the same gap in TUIs: the terminal exposes a grid of cells, but not a tree describing the controls, roles or their state.

But the same discussion gives us a hint: <a href="https://github.com/AccessKit/accesskit" target="_blank" rel="noopener noreferrer"><code>AccessKit</code></a>! 🧰  
A library for building accessible applications which provides a "semantic tree".  
A semantic tree looks like this in principle:

<pre style="display: table; width: fit-content; max-width: 100%; box-sizing: border-box; margin: 0.5rem 0; padding: 0.5rem 1rem;">
<code style="display: block; margin: 0;">Name                  Role       Children
▾ Recipe               window     1
  ▾ Steps              list       3
    Chop veg           list item  0
    Add Ratatui        list item  0
    Cook               list item  0</code></pre>

<q>How about we integrate AccessKit into Ratatui so that TUI applications can expose their semantic tree to the agent?</q>

Good thinking, however there is an architectural limitation: Ratatui is an <a href="https://ratatui.rs/concepts/rendering/#what-is-immediate-mode-rendering" target="_blank" rel="noopener noreferrer">immediate mode</a> library, which means the widget tree is not preserved in the terminal cells:

<pre style="display: table; width: fit-content; max-width: 100%; box-sizing: border-box; margin: 0.5rem 0; padding: 0.5rem 1rem;">
<code style="display: block; margin: 0;"> application state
        │
        ▼
 render widgets
        ├ ─ ─ ─ ─► <i>widget semantics are lost here</i>
        ▼
  Buffer<Cell>
        │
        ▼
     terminal</code></pre>

So it makes sense to introduce a **new** semantic layer for Ratatui!

---

## **Introducing <span style="color: #E8AAA4;">molerat</span>**

<img src="https://raw.githubusercontent.com/orhun/molerat/refs/heads/main/assets/molerat-logo.png" style="width: 20%"/>

<a href="https://github.com/orhun/molerat" target="_blank" rel="noopener noreferrer"><strong>molerat</strong></a> is a semantic layer for Rust UI applications, built on AccessKit.

- It provides a semantic tree to **screen readers** (via <a href="https://github.com/orhun/molerat#screen-readers" target="_blank" rel="noopener noreferrer">AT-SPI</a>) and **agents** (via <a href="https://github.com/orhun/molerat#agents" target="_blank" rel="noopener noreferrer">MCP</a>).
- It maps the common UI widgets to semantic roles, states and actions.
- It is not tied to Ratatui, though Ratatui is used by the examples.

Here is the demo:

<video controls muted width="100%">
  <source src="/introducing-molerat/molerat-demo-with-intro.mp4" type="video/mp4">
</video>

<center><sup>
Molerat exposes the TUI's semantic tree to a screen reader and an agent at the same time!
</sup></center>

And here is how the screen reader sees the TUI:

<img src="/introducing-molerat/accerciser.png" style="width: 55%"/>

<q>It's great that visually impaired people can now use TUIs!</q>

Yup, and the agents can now operate TUIs as well! Here are some examples:

<video controls muted width="100%">
  <source src="/introducing-molerat/molerat-knife.mp4" type="video/mp4">
</video>

<center>
<a href="https://github.com/bl4ckr0ss3/knife" target="_blank" rel="noopener noreferrer">knife</a> (a reverse-engineering TUI) <strong>solving a crackme challenge</strong>.
</center>

<br>

<video controls muted width="100%">
  <source src="/introducing-molerat/molerat-bugstalker.mp4" type="video/mp4">
</video>

<center>
<a href="https://github.com/godzie44/BugStalker" target="_blank" rel="noopener noreferrer">BugStalker</a> (a Rust debugger) <strong>debugging an application</strong>.
</center>

And with that, we have reproduced the same debugging workflow described in the <a href="https://blog.jetbrains.com/rust/2026/11/10/debugging-rust/" target="_blank" rel="noopener noreferrer">original blog post</a>, but this time in the terminal!

<q>Is molerat limited to the terminal applications?</q>

Not at all! It is just an additional communication layer for agents and screen readers.  
This is what the architecture diagram looks like if we use it with Ratatui, for example:

<pre style="display: table; width: fit-content; max-width: 100%; box-sizing: border-box; margin: 0.5rem 0; padding: 0.5rem 1rem;">
<code style="display: block; margin: 0;">                  application state
                         │
            ┌────────────┴────────────┐
            │                         │
            ▼                         ▼
     Ratatui renderer          <span style="color: #E8AAA4;">Molerat publisher</span>
            │                         │
            ▼                         ▼
      terminal cells            AccessKit tree
            │                         │
            ▼                  ┌──────┴──────┐
          human                ▼             ▼
                            AT-SPI           MCP
                               │              │
                               ▼              ▼
                         screen reader      agent</code></pre>

As you can see, it's just a new layer which _publishes_ the semantic tree, so it can be integrated with any type of application, not just TUIs!

<q>How do we integrate molerat then?</q>

The most crucial part is to describe your UI's semantic tree:

```rust
// for agents
let mut molerat = Molerat::<Message>::new_mcp("Rat")?;

// for screen readers
let mut molerat = Molerat::<Message>::new_atspi("Rat");

// publish the semantic tree
molerat.publish(|ui| {
    ui.list_box("steps", "Ratatouille steps", |ui| {
        ui.list_box_option("chop", "Chop vegetables").selected(true);
        ui.list_box_option("cook", "Cook until render");
    });
    ui.paragraph("instructions", "Chop the vegetables.");
    ui.progress("progress", "Cooking progress", 1.0, 0.0, 3.0);
});
```

Here is how some Ratatui widgets translate into molerat semantic components:

| **Ratatui**                                                                                                                                                                                                                                                                                     | **<span style="color: #E8AAA4;">molerat</span>**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <a href="https://docs.rs/ratatui/latest/ratatui/widgets/struct.List.html" target="_blank" rel="noopener noreferrer">List</a>                                                                                                                                                                    | <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.list_box" target="_blank" rel="noopener noreferrer"><code>list_box</code></a> and <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.list_box_option" target="_blank" rel="noopener noreferrer"><code>list_box_option</code></a>                                                                                                                                                                                                                                                                                                                                  |
| <a href="https://docs.rs/ratatui/latest/ratatui/widgets/struct.Paragraph.html" target="_blank" rel="noopener noreferrer">Paragraph</a>                                                                                                                                                          | <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.paragraph" target="_blank" rel="noopener noreferrer"><code>paragraph</code></a>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| <a href="https://docs.rs/ratatui/latest/ratatui/widgets/struct.Gauge.html" target="_blank" rel="noopener noreferrer">Gauge</a>                                                                                                                                                                  | <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.progress" target="_blank" rel="noopener noreferrer"><code>progress</code></a>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| <a href="https://docs.rs/ratatui/latest/ratatui/widgets/struct.Table.html" target="_blank" rel="noopener noreferrer">Table</a>                                                                                                                                                                  | <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.table" target="_blank" rel="noopener noreferrer"><code>table</code></a>, <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.row" target="_blank" rel="noopener noreferrer"><code>row</code></a>, and <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.cell" target="_blank" rel="noopener noreferrer"><code>cell</code></a>                                                                                                                                                                                                                  |
| <a href="https://docs.rs/ratatui/latest/ratatui/widgets/struct.Block.html" target="_blank" rel="noopener noreferrer">Block</a>                                                                                                                                                                  | <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.group" target="_blank" rel="noopener noreferrer"><code>group</code></a>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Custom widgets (e.g. <a href="https://docs.rs/ratatui/latest/ratatui/widgets/canvas/struct.Canvas.html" target="_blank" rel="noopener noreferrer">Canvas</a> or <a href="https://docs.rs/ratatui/latest/ratatui/widgets/struct.Chart.html" target="_blank" rel="noopener noreferrer">Chart</a>) | Describe meaningful content with <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.group" target="_blank" rel="noopener noreferrer"><code>group</code></a>, <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.text" target="_blank" rel="noopener noreferrer"><code>text</code></a> or <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.list" target="_blank" rel="noopener noreferrer"><code>list</code></a> & expose available actions with <a href="https://docs.rs/molerat/latest/molerat/struct.Ui.html#method.button" target="_blank" rel="noopener noreferrer"><code>button</code></a> |

<q>So that's for the visual part. How about the agent or screen reader actions?</q>

Good question! The actions are described in the semantic tree as well. For example, a button can be described like this:

```rust
ui.button("save", "Save")
    .on_click(|| Message::Save);
```

And then they need to be handled in the application code:

```rust
for message in molerat.messages() {
    match message {
        Message::Save => { /* update app state */ }
    }
}
```

Eventually, this creates a feedback loop:

<pre style="display: table; width: fit-content; max-width: 100%; box-sizing: border-box; margin: 0.5rem 0; padding: 0.5rem 1rem;">
<code style="display: block; margin: 0;"> observe ─&gt; choose action ─&gt; app updates ─&gt; republish
    ▲                                            │
    └────────────────────────────────────────────┘</code></pre>

And that's it!

The agent/screen reader can now operate the TUI, while the human watches/hears it in real-time.

---

## **Closing**

This is still a new area, and there's plenty to explore!

Glad that rats are leading the way.

<div style="display: flex; align-items: center; gap: 0.75rem;">
  <img src="https://raw.githubusercontent.com/orhun/molerat/refs/heads/main/assets/molerat-logo.png" style="width: 10%; "/>
  <a href="https://github.com/orhun/molerat" target="_blank" rel="noopener noreferrer" style="color: #E8AAA4;"><b>molerat</b> on GitHub</a>
</div>
