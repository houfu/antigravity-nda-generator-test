# Antigravity NDA Generator Test

## Project Overview

This repo tries to demonstrate that IDEs like Google Antigravity can be used /for legal tasks -- in particular generating a Non-Disclosure Agreement.
As a demo, the repo only does basic generation. If you would like to adapt it for your own workflow or try it out yourself, fork this repo.

## Directory Structure

* `/output/` - A temporary folder to store generated NDAs
  * `{nda-short-title}` - Each generated NDA is stored in its own folder using a short memorable title
* `/docs/` - documentation for specific workflows
* `/templates` - folder to store templates
  * `{template-short-title}.md` - Each template is stored as a markdown file using a short memorable title

## Common Development workflows

### Generate an Agreement

Core Phases: SELECT -> COLLECT -> GENERATE

1. COLLECT: Pick the agreement to generate based on the user's request.
  * At present, only mutual NDAs is available.

User: "I would like to generate a non-disclosure agreement."
Assistant: I will select the `/templates/mutual-nda.md`

User: "Please get me a employee share benefits scheme agreement."
Assistant: "Sorry, I can't help with that."

2. COLLECT: Read the template for variables and if necessary, ask the user for all the outstanding information to complete the variables.
  * First, read the template. For example, the mutual non-disclosure template is at `/templates/mutual-nda.md`
  * Second, collect all the variables in the template. In the template file, variables that need to be filled are encapsulated in double curly braces with a descriptive short name. For example, the template text is `(1) {{Party's name}}, registered at {{Party's address}}` -> There are two variables, `Party's name` which is the name of the party in the agreement, and `Party's address`, which is the address of that party. 
  * Third, collect from the user all the context required to complete the agreement.
  
Assistant: I read the mutual NDA template. I found two variables -- `Party's name` and `Party's address`.
Assistant: What is the Party's name?
User: ABC Co.
Assistant: What is the Party's address?
User: 123 Templeton Street.
Assistant: I have collected all the variables. 

User: I would like a mutual NDA agreement with ABC Co.
Assistant: I read the mutual NDA template. I found two variables -- `Party's name` and `Party's address`.
Assistant: What is the Party's address?
User: 123 Templeton Street.
Assistant: I have collected all the variables. 

3. GENERATE: When the template has been selected, create the agreement with all variables filled in a new folder in `/output` as a new markdown file.