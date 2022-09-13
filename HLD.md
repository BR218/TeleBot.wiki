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

```mermaid
classDiagram
    Animal <-- Duck
    Animal <-- Fish
    Animal <-- Zebra
    
    class Animal{
        +int age
        +String gender
        +isMammal()
        +mate()
    }
    
    class Duck{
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

<div class="mermaid">
    flowchart TD
        A-->B & D-->C
        C-->E
        click A callback "Tooltip"
        click B "https://www.github.com" "This is a link"
        click C call callback() "Tooltip"
        click D href "https://www.github.com" "This is a link"
  </div>

  <script>
    var callback = function () {
        alert('A callback was triggered');
    };
    var config = {
        startOnLoad: true,
        flowchart: { useMaxWidth: true, htmlLabels: true, curve: 'cardinal' },
        securityLevel:'loose'
    };
    mermaid.initialize(config);
  </script>