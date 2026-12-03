{
"title": "Agentic Pharo: a blog series on AI coding agents working in Pharo",
"layout": "blogpost",
"publishDate": "2026-12-03"
}

Berger-Levrault and Inria's EVREF team have published [Agentic Pharo](https://evref-bl.github.io/series/agentic-pharo/), a three-part blog series on letting AI agents work with live Pharo images. It covers three open-source projects, from the server that runs within an image to the plugin that an agent host installs.

- **Part 1: [Pharo MCP: let AI agents work inside a Pharo image](https://evref-bl.github.io/posts/pharo-mcp/)**
  An introduction to the Model Context Protocol (MCP) and how Pharo MCP brings it into a running Pharo image, with IDE tools and a generic server for your own tools, resources, and prompts.
- **Part 2: [PLexus: as many Pharo images as your agent needs](https://evref-bl.github.io/posts/plexus/)**
  Why one Pharo image is not enough for an agent, and how PLexus manages several images and exposes all their tools through a single server.
- **Part 3: [The pharo-agent plugin: Pharo for your coding agent, in one install](https://evref-bl.github.io/posts/pharo-agent-plugin/)**
  How the pharo-agent plugin adds Pharo MCP, PLexus and their guidance to Claude Code, Codex and OpenCode with a single install.

The code of all three is on GitHub, in the [Evref-BL](https://github.com/Evref-BL) organization.

Read the whole series: [https://evref-bl.github.io/series/agentic-pharo/](https://evref-bl.github.io/series/agentic-pharo/)