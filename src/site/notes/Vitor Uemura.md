---
{"dg-publish":true,"permalink":"/vitor-uemura/","pinned":true,"tags":["gardenEntry"],"dg-note-properties":{"cover":"Images/distracted-trans2.png"}}
---

![distracted-trans2.png\|700](/img/user/Images/distracted-trans2.png)

# U N D E R B L O G

> [!Example] ORÁCULO - abra um post aleatório
> ->[🔮🔮🔮](/~random/) <-

> [!Info] Contatos
> - www.vitoruemura.com
> - vitoruemura@tuta.io

---
# PUBLICAÇÕES 
```base
filters:
	or:
		- file.hasTag("desenho")
		- and: 
			- file.hasTag("outro")  

views:
  - type: cards
    name: Galeria Desenhos
    imageFit: "contain"
    order:
      - file.name
    sort:
      - property: date
        direction: DESC
    image: note.cover
    cardSize: 350
    imageAspectRatio: 1

```