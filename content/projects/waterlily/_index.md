---
draft: false
date: '2026-12-05T19:55:14+01:00'
title: 'Waterlily, Mon moteur de jeu.'
current-project-name: Waterlily
---

# Waterlily

Mon Moteur de jeu, en cours de construction, donc tous composants et modules sont sujets à des modification majeurs.

## Composants, architecture

Le project comporte comme composants:

- FrameGraph,
- Render Hardware Interface pour abstraire le rendu,
- une implémentation RHI avec Vulkan,
- Assets Conditionning Pipeline,
- Gestion de la mémoire,
- Ses propres implémemntations de structures données; Array, HashMap,
- Ses propres classes string; String, StringRef, StringID,
- Sa propre bibliothèque mathématique,
- Un logger,
- Serialization,
- Un système de signaux-connection,

## Shaders

Coté shader nous avons:

- PBR,
- Deferred Shading,
- Shadow map,

## Fonctionnalités en cours de développement

Encore en construction, et n'est pas utilisable:

- Message Bus,
- Système de reflection,
- Dans les shaders, les bindings et locations sont encore mis en durs dans le code,

## Code source

[Consulter le code source sur GitHub]({{< params "githubProfileURL" >}}{{< param "current-project-name" >}}/)
