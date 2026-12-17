# Portfolio MCP Server: making a portfolio queryable

## Problem

A conventional portfolio is a list of pages and links. It does not expose structured project data to the AI clients increasingly used by engineers and recruiters. The Portfolio MCP Server turns the portfolio into a read-only MCP service that can answer questions about projects, technologies, experience, and role fit.

## Architecture

The server is a Python package published to PyPI. It uses the Model Context Protocol over stdio and also supports a browser-based demo. A bundled JSON data file provides the project and profile records, with a refresh path from the public GitHub repository when available and a bundled fallback when it is not.

The service exposes seven tools: list projects, retrieve project details, search by stack, select a flagship project, summarize the resume, match a job description, and report data freshness. It also exposes portfolio resources and prompts for a guided tour and fit evaluation. The tools are deliberately read-only so a client can inspect the portfolio without approval for mutations.

## Evaluation

The repository runs linting, type checking, unit tests, and a stdio smoke test in CI. The package is published to PyPI and is discoverable through the official MCP registry. The browser demo exercises the same project data and matching behavior in a user-facing flow.

The evaluation target is protocol and data-flow correctness rather than a claim that keyword overlap measures job fit. The README states that job-description matching is a lightweight ranking aid. That boundary is important because the output is meant to help someone navigate the work, not make an employment decision.

## Failure cases and limits

The service depends on the quality and freshness of its bundled project data. Online refresh can fail, in which case the package uses its fallback snapshot. Keyword matching can miss semantic equivalence and can overvalue repeated terms. MCP client setup also varies, so the README documents client-specific connection commands and a browser alternative.

## Ayush's contribution

Ayush designed the data model, MCP tools, resources, prompts, package entry point, fallback behavior, test suite, CI, PyPI release, browser matcher, and documentation. The project demonstrates protocol implementation and product thinking at the same time: it solves a real portfolio-navigation problem while keeping the interface read-only, testable, and explicit about what its matching score means.

## Links

- [Repository](https://github.com/ayush-s-tomar/portfolio-mcp-server)
- [PyPI package](https://pypi.org/project/portfolio-mcp-server/)
- [Browser demo](https://ayush-s-tomar.github.io/portfolio-mcp-server/)
- [MCP registry](https://registry.modelcontextprotocol.io/)
