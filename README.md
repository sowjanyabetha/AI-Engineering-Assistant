**AI Engineering Assistant**

An AI-powered developer assistant designed to help developers explore code repositories, search source files, read code and understand existing application logic.

This project uses Python and Google's Gemini API to explore how LLMs and tool-calling workflows can support everyday software engineering tasks.

**What does it do?**

The goal is to build an assistant that allows developers to interact with a codebase using natural language instead of manually searching through multiple files.

For example, a developer could ask:

- Where is the authentication logic implemented?

- Find the payment processing functionality.

- Show me the files available in this repository.

- Read the authentication service and explain its implementation.

The assistant uses repository tools to locate and retrieve relevant source code.


**Current Features**

The following functionality has been implemented:

- Repository File Listing: Lists supported source-code and documentation files, including files inside nested directories.

- Code Search: Searches repository files for matching keywords and returns relevant lines with file names and line numbers.

- File Reading: Reads the contents of individual files within the configured repository.

- Repository Configuration: Supports configuring a local repository path through environment variables.

- File Access Validation: Restricts file access to the configured repository directory.

- Gemini Integration: Includes an initial agent prototype exploring Gemini API integration and function calling.

- Automated Tests: Includes pytest tests for repository search, file listing, file reading and basic security validation.


**Technology Stack**

- Python

- Google Gemini API

- LLM Function Calling

- Python-dotenv

- Pytest

- Java (sample repository)

- Git