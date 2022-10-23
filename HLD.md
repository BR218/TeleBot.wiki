# TeleBot High Lavel Design
**This design for development purpose only**
## Abilities

1. Pip instalable package
2. Create project from command line
3. Supports detachable modules
4. Have its own module store
5. Install modules from command line
6. Easy deployment on cloud
7. Database integration (DB Module)
8. Controller UI (UI Module)
9. Manual chat (UI Module)
10. Chatbot (AI Mdule)

## Framework folder structure

    TeleBot
      core
        templates
      plugins
      main.py

## Features

1. Command line tool for project generation
2. Command line tool for mmanagement


## Commands
1. `telebot init project_name` it will initialize a project

## Project folder structure

    project_name
      settings
        setting.py
        config
        .key
      handlers
        command
        forms
        text
      modules
      main.py
      .gitignore

### `settings`
All bot related setting should be there
It may contain more thes 2 files
#### `config`
All bot related data and secrets will be in this file
#### `.key`
This is the key file to decryept secrets in config

<!-- ## Project structure -->

```mermaid
classDiagram

    Animal <-- Zebra
    
    class Animal{
        +int age
        +String gender
        +isMammal()
        +mate()
    }
    
    class TeleBot{
      +String beakColor
      +swim()
      +quack()
    }
    
    class Fish{
      -int sizeInFeet
      -canEat()
    }
    
    class Zebra{
      +bool is_wild
      +run()
    }

```
