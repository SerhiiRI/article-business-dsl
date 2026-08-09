<div align="center">
  <h1>Bridging the Semantic Gap</h1>
  <p><strong>Serhii Riznychuk</strong></p>
  <p>2026</p>
</div>

<br>

## About This Series

This repository contains a series of articles dedicated to a chronic pain point in modern software engineering: the **Semantic Gap** between business requirements and codebase reality. 

For years, the industry has tried to patch this gap with process methodologies (Scrum, Agile) and drawing conventions (UML). But these tools only optimize *how* we describe tasks, not the shared vocabulary we use to understand them. As a result, code inevitably degrades under business pressure, and God-functions become the norm.

These articles explore why both the OOP establishment and the "hacker anarchy" fail at this communication layer, and propose a pragmatic architectural solution: **Business-Data-DSL**. It is a language-neutral format that describes business logic using Directed Acyclic Graphs (DAGs) in JSON. No theoretical fluff, no new programming languages to learn—just a practical approach to building a shared, executable contract between managers and engineers.

## Table of Contents

The original articles are written in Ukrainian and formatted as `.org` files for native GitHub rendering. 

* 📁 **[english/](./english/)**
  * [Part 1. The Problem. Why business and engineering speak different languages](./english/01_philosophy.org)
  * [Part 2. The Solution. Your own language in a business reality](./english/02_solution.org)
  * [Part 3. Commando. A format that executes](./english/03_commando.org)
  * [Part 4. Patterns. When the format becomes a machine](./english/04_patterns.org)
* 📁 **[ukrainian/](./ukrainian/)**
  * [Частина 1. Проблема. Чому бізнес та інженерія говорять різними мовами](./ukrainian/01_philosophy.org)
  * [Частина 2. Рішення. Власна мова в реаліях бізнесу](./ukrainian/02_solution.org)
  * [Частина 3. Commando. Формат, який виконується](./ukrainian/03_commando.org)
  * [Частина 4. Патерни. Коли формат стає машиною](./ukrainian/04_patterns.org)
* 📁 **[polish/](./polish/)**
  * [Część 1. Problem. Dlaczego biznes i inżynieria mówią różnymi językami](./polish/01_philosophy.org)
  * [Część 2. Rozwiązanie. Własny język w realiach biznesu](./polish/02_solution.org)
  * [Część 3. Commando. Format, który się wykonuje](./polish/03_commando.org)
  * [Część 4. Wzorce. Kiedy format staje się maszyną](./polish/04_patterns.org)

## Internationalization (i18n)

The text is available in Ukrainian (the original), Polish and English. The Ukrainian version is the source of truth: if the translations ever diverge, it wins.

## The `commando` Library

The practical implementation of the graph executor discussed in Parts 3 and 4 is not just a concept. It is a working open-source Clojure library. You can find the engine here:

🔗 **[funkcjonariusze/commando](https://github.com/funkcjonariusze/commando)**

## License

This repository uses dual licensing to protect the text while keeping the technical solutions open:

* **Article Text:** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt the material as long as appropriate credit is given.
* **Code Snippets & JSON Examples:** Licensed under the [MIT License](https://opensource.org/license/mit). Feel free to use them in your own projects.
* **Commando Library:** Distributed under the [Eclipse Public License 2.0](https://www.eclipse.org/legal/epl-2.0/).
