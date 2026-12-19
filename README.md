# Volunteer Connect

A mobile-first web prototype for discovering and organizing local volunteer opportunities.

## Features

- Browse volunteer opportunities on a map-style interface.
- Search and filter opportunities by category.
- Create an opportunity by placing a pin on the map.
- Explore sample organization chats, a user profile, activity history, and rewards.
- Earn and redeem points in the prototype; selected state is saved in browser `localStorage`.

## Run locally

Open `src/main/webapp/index.html` in a browser. The project is a static front-end prototype and does not require a backend or database.

## Pages

| Page | Description |
| --- | --- |
| `index.html` | Opportunity map and pins |
| `explorar.html` | Search and category filters |
| `chats.html` | Sample conversations |
| `crear.html` | Create an opportunity and place it on the map |
| `perfil.html` | Profile and activity |
| `recompensas.html` | Rewards catalog and point redemption |

All pages are under `src/main/webapp/`.

## Built with

HTML, CSS, and vanilla JavaScript. Sample opportunity and chat data lives in `src/main/webapp/js/data/`.

## Scope

This repository is a front-end prototype: data is local/sample data, the map is not connected to a live mapping service, and there is no authentication or server-side API.