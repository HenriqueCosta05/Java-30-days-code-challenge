<h1 align="center">Java 30 Days Code Challenge</h1>
<h3 align="center">Small Java command line projects built with Clean Architecture and no external libraries</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
</p>

A personal challenge to build small Java projects. **Status:** in progress, 2 of 30 done.

| # | Project | What it does |
| --- | --- | --- |
| 01 | [Task Tracker](01_TaskTracker/README.md) | Add, update, delete and list tasks, stored in a JSON file |
| 02 | [GitHub Activity](02_GithubActivity/README.md) | Show a GitHub user's recent public activity, with filters and a 10-minute cache |

## How they are structured

![Main wires a CLI adapter to use cases and domain; infrastructure implements the ports](.github/assets/layers.svg)

## Build and run

Each project is built from its own folder with a JDK:

```bash
cd 01_TaskTracker
javac -d out $(find src -name "*.java")
java -cp out Main list
```

```bash
cd 02_GithubActivity
javac -d out $(find src -name "*.java")
java -cp out Main <github-username> --limit=10
```

The `task-cli` and `github-activity` names in the project READMEs are shorthand for `java -cp out Main`; no launcher scripts are included. Project 02 has tests (see its README).
