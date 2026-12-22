---
layout: page
title: Zoro
description: A firewall between AI agents and MCP tools (ETHGlobal Mumbai)
importance: 1
category: agentic-ai
github: https://github.com/Nouman-wp/Zoro-MCPGuard
---

**Team project, ETHGlobal Mumbai** · [Showcase](https://ethglobal.com/showcase/zoro-eg0dr) · [Live demo](https://zoro-mcp-guard.vercel.app/) · [GitHub](https://github.com/Nouman-wp/Zoro-MCPGuard) · [Participation certificate](/assets/pdf/ETHGlobal_Mumbai_Certificate.pdf)

**My role:** agentic AI engineer and frontend developer. I added features on the agent side and in the web interface (TypeScript, Next.js, React).

AI agents increasingly call tools through the Model Context Protocol (MCP). A tool's description can be changed after a user approves it, or can hide instructions aimed at the model. Zoro is a security gateway that sits between the agent and its MCP servers:

- it exposes only **audited versions** of each tool;
- it **checks every call** before it reaches the tool;
- it **holds risky actions** until a person approves them;
- its verdicts are recorded on **Hedera** and **ENS**, so the audit trail can be checked independently.

Zoro is one half of my interest in trustworthy agentic AI: an agent should be trusted not because it sounds sure, but because its actions can be checked.
