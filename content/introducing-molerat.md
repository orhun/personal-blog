+++
title = "Molerat: Accessibility meets the terminal"
date = 2026-11-20

[taxonomies]
categories = ["Projects"]
+++

Making terminal applications more accessible for both humans and agents!

<!-- more -->

<!-- Intro: debugging talk / wanting an agent to operate a TUI while you watch -->

## Accessibility problem

<!-- Guidance: connect screen-reader users and agents; both need interface meaning. -->

```text
       terminal cells
      /              \
 screen reader      AI agent
       \              /
       need semantics
```

```text
roles · hierarchy · focus · selection · values · actions
```

## Ratatui architecture problem

```text
 application state
        │
        ▼
 render widgets
        │
        ▼
  Buffer<Cell>
        │
        ▼
     terminal
```

<!-- Guidance: meaning is lost by the time the UI becomes terminal cells. -->

## Molerat

<!-- Guidance: semantic layer for Ratatui; one app state, regular rendering plus published UI. -->

```text
                  application state
                         │
             ┌───────────┴───────────┐
             ▼                       ▼
      Ratatui renderer        Molerat publisher
             │                       │
             ▼                       ▼
       terminal cells           semantic tree
                                     │
                           ┌─────────┴─────────┐
                           ▼                   ▼
                         AT-SPI               MCP
                           │                   │
                           ▼                   ▼
                     screen reader           agent
```

### AccessKit

<!-- Guidance: semantic tree, platform adapter, AT-SPI / Orca. -->

```text
 AccessKit tree
       │
       ▼
 accesskit_unix
       │
       ▼
     AT-SPI ─────> Orca / Accerciser
       │
       └── action request ──> Message ──> app.update
```

### MCP

<!-- Guidance: stdio bridge plus local IPC; semantic inspection and named actions. -->

```text
 MCP client
     │
     │ stdio
     ▼
 molerat-mcp
     │
     │ private local IPC
     ▼
 Molerat-enabled TUI
```

```rust
enum Message {
    Select(TaskId),
    SetSearch(String),
    Save,
}

let mut molerat = Molerat::<Message>::new_mcp("Rat")?;

molerat.publish(|ui| {
    ui.list_box("tasks", "Tasks", |ui| {
        for task in &app.tasks {
            let id = task.id;
            ui.list_box_option(id.to_string(), task.title.as_str())
                .selected(Some(id) == app.selected)
                .focused(Some(id) == app.selected)
                .on_click(move || Message::Select(id));
        }
    });
});

for message in molerat.messages() {
    app.update(message);
}
```

<video controls muted width="100%">
  <source src="/debugging-bugstalker-mcp.mp4" type="video/mp4">
</video>

<video controls muted width="100%">
  <source src="/crackme-knife-mcp.mp4" type="video/mp4">
</video>

https://crackmes.one/crackme/6ab2c094c2d73ca6ae44d7f6

https://www.joshka.net/betamax/testing/visual-development/

Send PR to Knife and BugStalker
Propose to Codex
Mention Ratty

## Another approach

<!-- Guidance: Ratty MCP controls the terminal; contrast with Molerat's opt-in semantic interface. -->

```text
        agent
          │ MCP
          ▼
       Ratty ──────> terminal I/O ──────> any TUI
```

```text
        agent
          │ MCP
          ▼
      Molerat ────> semantic actions ───> opted-in TUI
```

## Closing

<!-- Guidance: current status, limitations, invitation to try/contribute. -->
