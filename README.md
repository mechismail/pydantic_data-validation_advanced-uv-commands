# Pydantic Data Validation with `uv`

## Project Overview

This project demonstrates **robust data validation and parsing in Python** using **Pydantic**, combined with **modern dependency and environment management using `uv` instead of traditional `pip`**.

The goal is to show **production-ready Python practices** for handling user input, API payloads, and JSON data safely and efficiently.

---

## Why This Project?

In real-world applications (APIs, ML pipelines, GenAI systems):

- Input data is often **untrusted or inconsistent**
- Manual validation using `if/else` logic does not scale
- Dependency mismatches cause **environment issues**

This project solves these problems by:

- Enforcing **schema-based validation** with Pydantic
- Using **`uv` for fast, reproducible, and isolated environments**

---

## Project Structure

```text
pydantic_data_validation/
│── main.py
│── models.py
│── requirements.txt
│── README.md
│── .vscode/
│   └── settings.json

### UV commands
1.Creating all porject dependent files   > uv init
2.Creating virtual  environment          > uv venv --python 3.11 .venv
3.Activating  Environment                >.venv\Scripts\activate
4.Create requirements.txt file and store all libraries required for installation
5.install requirements. txt              > uv pip install -r requirements.txt

```
