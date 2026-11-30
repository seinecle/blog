---
layout: post
title: "Coder avec l'IA en utilisant la voix"
permalink: /discuter-codex-voix/
published: true
date_readable: 30 novembre 2026
last_modified_at_readable: 30 novembre 2026
categories: [AI, avatar, voice, codex, server]
---
*article traduit en français avec IA, depuis [l'original](https://nocodefunctions.com/blog/discussing-codex-voice/) que j'ai écrit en anglais sans IA*

Depuis plus d'un an maintenant, [ChatGPT dispose d'un mode vocal](https://chatgpt.com/fr-FR/features/voice/) qui permet d'interagir naturellement avec l'application, simplement en lui parlant.
La conversation est fluide, il ne s'agit pas d'une simple transcription de la parole en texte.
ChatGPT répond avec une voix humaine réaliste et reconnaissable.
Comme dans toute conversation, on peut marquer des hésitations, interrompre le fil de la discussion, se répéter ou reformuler ses propos : tout cela est géré avec fluidité, comme lorsqu'on parle à un être humain.

**Pendant ce temps, coder avec l'IA dans un terminal est resté une activité largement fondée sur la rédaction de prompts. Mais cela pourrait changer.**

Sans grande annonce, le 18 septembre, OpenAI a introduit une nouvelle fonctionnalité dans son outil Codex :

> "Added experimental /voice conversations with live transcripts and microphone controls on supported builds, enabled through /experimental"
> - Codex, version [0.155.0](https://github.com/openai/codex/releases?q=0.155&expanded=true#release-rust-v0.155.0)

## Petit détour : qu'est-ce que Codex ?

Codex est un outil d'OpenAI qui, tout comme ChatGPT, permet à un utilisateur de dialoguer avec une IA.
La différence est que l'interface dans laquelle on saisit ses prompts est un « terminal », et non l'onglet de navigateur ou l'application mobile auxquels nous sommes habitués :

<img width="1651" height="941" alt="TUI_New" src="https://github.com/user-attachments/assets/ae3c3a4c-33df-4e3a-b954-b280d02dba16" />

On parle de « Terminal User Interface » (TUI), ou encore de « Command Line Interface » (CLI), c'est-à-dire d'interface en ligne de commande.

Ce type d'interface est particulièrement utile lorsqu'on travaille sur des serveurs : leurs capacités graphiques sont très limitées, d'où cette esthétique rudimentaire.
En contrepartie, cela permet d'utiliser l'IA directement sur le serveur, ce qui facilite considérablement toutes les opérations que l'on peut être amené à y effectuer : configuration, audits de sécurité, développement informatique, etc.
Codex dispose d'outils sophistiqués pour intervenir sur un ordinateur, qui ne sont pas inclus dans la version de ChatGPT que nous utilisons dans notre navigateur ou sur notre téléphone.

Codex est l'interface en terminal d'OpenAI, et ses concurrents proposent des solutions du même type :

- Anthropic propose [Claude Code dans le terminal](https://code.claude.com/docs/en/quickstart#step-1-install-claude-code)
- Google propose [Antigravity CLI](https://antigravity.google/product/antigravity-cli/)

(à ma connaissance, Anthropic et Google ne proposent pas encore de mode vocal dans le terminal)


## Retour à la voix, avec un problème

Le mode vocal dote donc Codex, dans le terminal, des mêmes capacités conversationnelles à l'oral que celles dont nous faisons l'expérience dans l'application ChatGPT.
Il suffit de saisir `/voice` dans le terminal pour que l'agent commence à converser oralement avec vous.

C'est sympathique, mais assez peu pratique : lorsque Codex tourne sur un serveur, ce dernier ne dispose ni de microphone ni de capacités audio.
Même si la fonctionnalité vocale existe, la machine ne peut donc pas vous « entendre ».

## La solution

Heureusement, plus tôt cette année (en février), OpenAI avait également fait évoluer Codex pour en faire une [plateforme générique pouvant être intégrée ou interfacée avec de nombreux environnements différents](https://openai.com/fr-FR/index/unlocking-the-codex-harness/), y compris depuis une machine distante.

Il est donc possible d'utiliser le microphone et les haut-parleurs de son ordinateur portable pour l'audio, tandis que Codex, installé sur cet ordinateur, se charge de transmettre le son dans les deux sens entre vous et Codex sur le serveur.

Je viens de tester : voici la marche à suivre, extrêmement simple.

- Installez Codex à la fois sur votre ordinateur portable et sur votre serveur.
- Redirigez le port `14500` vers votre ordinateur portable à l'aide d'un tunnel SSH (cela semble technique, mais ça prend deux secondes).
- Connectez-vous à votre serveur et lancez Codex : `codex app-server --listen ws://127.0.0.1:14500`

Plus rien à faire sur votre serveur, Codex y restera en mode « écoute ». Je suppose qu'on peut le lancer dans une session tmux pour qu'il continue à tourner indéfiniment.

- Sur votre ordinateur portable, ouvrez le terminal (Linux ou Mac) ou PowerShell (Windows) et saisissez : `codex --remote ws://127.0.0.1:14500 --cd /home/my-user`

Cela ouvre l'interface de Codex sur votre ordinateur portable. C'est là que vous allez travailler.

- Saisissez `/voice` ou appuyez sur `F8` et c'est tout : vous pouvez désormais parler à voix haute au modèle qui tourne sur votre serveur. Codex gère la connexion au serveur. Il vous répond, exécute des commandes et effectue des tâches pour vous.

## Démo

La démo ne montre pas le terminal, car il est de bonne pratique de ne pas exposer publiquement les entrailles de son serveur :-)

Voici l'enregistrement audio :

<audio controls preload="metadata" style="width: 100%;">
  <source src="https://github.com/user-attachments/files/35615800/audio_trimmed.mp3" type="audio/mpeg">
  Your browser does not support the audio player.
</audio>

## Ça fonctionne, mais est-ce que cela apporte un réel confort supplémentaire lorsqu'on code ?

Mes impressions après une heure d'utilisation :

1️⃣ Il faut être dans un endroit calme. Idéal pour le télétravail, peu pratique dans un bureau partagé.

2️⃣ La voix apporte une dimension humaine. On a l'impression de travailler avec un collègue plutôt que seul.

3️⃣ Cela fait évoluer la nature du travail : on passe de « saisir des commandes » à « discuter avec un collègue extrêmement intelligent, entièrement dédié à notre travail et disponible en permanence ».

4️⃣ C'est ergonomique et peu intrusif : F8 pour lancer ou arrêter la conversation, F9 pour couper ou réactiver le microphone. Il reste possible de saisir du texte dans le terminal lorsque c'est plus pratique. L'IA vous répond oralement lorsque vous avez fini de parler, mais elle ne cherche pas à entretenir la conversation sans raison.

Je serai ravi de partager mes impressions après une ou deux semaines d'utilisation !

Cela donne aussi un fond de vérité à ce mème qui montre les dernières touches dont j'ai encore besoin sur mon clavier 😁.

<img width="1254" height="1254" alt="Boîtier argenté aux touches d’autorisation" src="https://github.com/user-attachments/assets/6933ebfa-c4cc-4a61-943d-c1ccdac9c895" />


## Prochaines étapes 😱

(C'est une idée que m'a soufflée un ami lorsque je lui ai fait une démonstration de l'interaction vocale.)

Lors d'une [expérimentation précédente](https://nocodefunctions.com/blog/claude-gemini-on-debian-from-signal/), j'avais associé une carte SIM à mon serveur pour interagir avec lui par messages textuels via Signal.
Pas très pratique, je ne m'en sers plus.
Mais la carte SIM est toujours là.
Attendez, est-ce que je pourrais utiliser cette carte SIM pour passer de véritables appels téléphoniques et discuter de vive voix avec mon serveur ?

Imaginez : recevoir un appel de votre machine pour vous signaler une activité qui mérite votre attention, et en discuter avec elle. Ou bien l'appeler pour lui demander : « Tout va bien là-dessous ? » (Ou là-haut, je ne sais pas.)

---

## À propos de moi

Je suis [Clément Levallois](https://clementlevallois.net) et je dirige des formations d'enseignement supérieur en design interactif et jeux vidéo à GOBELINS Paris.
Je développe également des applications web de manière indépendante, pour apprendre, m'amuser et, si possible, être utile.

J'ai créé [Nocode Functions](https://nocodefunctions.com), [SlideLang](https://slidelang.com), [poser mes valises](https://posermesvalises.fr/) et [entourages](https://nocodefunctions.com/entourages/). Essayez-les et dites-moi ce que vous en pensez. Vos retours sont les bienvenus !

Les opinions exprimées ici sont les miennes et ne reflètent pas nécessairement celles de mon employeur ou de toute organisation à laquelle je suis affilié.

* **Email :** [analysis@exploreyourdata.com](mailto:analysis@exploreyourdata.com)
* **Bluesky :** [@seinecle](https://bsky.app/profile/seinecle.bsky.social)
* **Blog :** [Lire d'autres articles](https://nocodefunctions.com/blog) sur l'IA, le développement informatique et l'enseignement supérieur.
